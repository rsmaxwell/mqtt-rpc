# mqtt-rpc

RPC-style request/response messaging over **MQTT v5**, alongside the usual publish/subscribe model.

Many apps need both:

- **Request/response** for operations that need a specific reply (e.g. login, “get page list”)
- **Pub/sub** for streaming events (e.g. live updates)

HTTP is excellent at request/response but often falls back to polling to stay up-to-date. MQTT is built for pub/sub, and MQTT v5 adds features that make request/response patterns practical.

This project provides a small framework for implementing **RPC semantics over MQTT v5**, using the MQTT v5 *Response Topic* and *Correlation Data* fields.

---

## Concepts

### Broker
MQTT requires a broker (server) such as **Mosquitto**. Your broker should be secured appropriately if exposed beyond a trusted network.

### Responder (server)
A Responder subscribes to a **well-known request topic**, processes incoming requests, and publishes responses to the **response topic** provided by the requester.

### Requestor (client)
A Requestor publishes requests to the request topic and waits for a response on its own response topic. Requestors can only call methods supported by the Responder.

---

## Repository layout

This repo uses Git submodules:

- `mqtt-rpc-common` — shared DTOs / utilities
- `mqtt-rpc-requestor` — client-side request code
- `mqtt-rpc-responder` — server-side responder code
- `scripts/` — CI-oriented scripts (prepare/deploy, build metadata, etc.)

---

## Getting the code

Clone with submodules:

```bash
git clone --recurse-submodules git@github.com:rsmaxwell/mqtt-rpc.git
```

---

## Replies and reasons (0.0.12; typed inserts 0.0.13)

Every reply carries its outcome in a `status` user property, and its payload carries data only:

```json
{"code": 400, "reason": "argumentTooLarge", "inserts": ["data", 1024, 2048]}
{"code": 200, "reason": "success", "inserts": []}
```

- `code` — an HTTP-style number: 200, 400, 401, 403, 404, 409, 413 or 500.
- `reason` — a camelCase code from one flat list. The client maps it to fixed text in its own
  language; nothing in English is sent.
- `inserts` — zero or more JSON scalars (string, number or boolean) inserted into that text in
  order (`{0}`, `{1}`, ...): ids, versions, sizes, names the user gave, or *keys* the client turns
  into words. Each reason fixes the position, name and type of its inserts (the table below for
  mqtt-rpc's own reasons; the application documents its own). Never a password, token, raw
  exception text, SQL or server path.

Writers always send `inserts` (an empty array when there are none). `Status.of`, the
`RpcStatusException` factories and `Response.refusal` refuse a null or any other type of insert
with `IllegalArgumentException`. Readers are tolerant: a missing or null `inserts` is empty, a null
insert is `""`, unknown properties are ignored, and a missing or unknown `reason` is read by the
numeric code alone. Whole numbers are held as `Long` and other numbers as `Double`.

There are no other insert types. Units go in the text ("{0} MB"), the sender chooses the unit,
dates travel as ISO strings, and numbers are shown as plain digits.

0.0.13 renamed `values` to `inserts` (`Status.inserts()`, `RpcStatusException.getInserts()`) and
made inserts typed. It does not read 0.0.12 replies: requestor and responder are upgraded together.

A handler refuses a request by throwing `RpcStatusException` (unchecked), for example
`RpcStatusException.conflict("fragmentChanged", 42)`, or by returning
`Response.refusal(code, reason, inserts...)`.

### Reasons sent by mqtt-rpc itself (`Reasons`)

| Reason | Inserts | Meaning |
|---|---|---|
| `success` | — | Every successful reply |
| `requestTooLarge` | maximum bytes (number), actual bytes (number) | Code 413: the request is larger than the responder accepts (0.0.14) |
| `requestUndecodable` | — | The request could not be read |
| `requestMissing` | — | The request was empty |
| `functionMissing` | — | The request named no function |
| `functionUnknown` | function (string) | No handler for that function |
| `argumentMissing` | name (string) | A required argument is missing |
| `argumentNull` | name (string) | An argument that needs a value is null |
| `argumentWrongType` | name, expected kind, actual kind (all strings) | Kinds: `string`, `integer`, `decimal`, `number`, `boolean`, `object`, `array`, `byteBuffer`, `byteArray`, `other` |
| `argumentOutOfRange` | name (string) | Outside the range of its type |
| `argumentWrongSize` | name (string), expected bytes (number), actual bytes (number) | Byte array of the wrong size |
| `argumentTooLarge` | name (string), maximum bytes (number), actual bytes (number) | Byte array too large |
| `argumentInvalid` | name (string) | An argument a handler found not valid |
| `tokenExpired` | — | The caller's token has expired |
| `unexpectedError` | reference (string) | The server could not complete the request |

`unexpectedError`: when a handler throws an exception that is not an `RpcStatusException`, or
throws `RpcStatusException.unexpected(cause)`, the reply is 500 `unexpectedError` with the request's
correlation reference (its first 8 characters, as in the `corr=` of the log) as the insert, and the
exception is logged on the server with the same reference. Its text is never sent.

Applications add their own reasons to the same flat list and document them with their clients.

### Request size limit (0.0.14)

`MessageHandler` accepts request payloads up to `DEFAULT_MAX_REQUEST_BYTES` (20 MiB); an application
can change this with `setMaxRequestBytes(int)`. Keep it below the broker's maximum packet size (a
larger packet never reaches the responder). A larger request is refused with 413 `requestTooLarge`
(maximum, actual) without reading its payload, provided it names a response topic and correlation
data; otherwise it is logged and dropped. Before 0.0.14 an oversized request was always dropped
without a reply.

From 0.0.15 the request decoder accepts a single JSON string as long as the request limit (Jackson's
own default is 20,000,000 characters), so a large base64 argument near the limit is read rather
than refused as `requestUndecodable`.
