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

## Replies and reasons (0.0.12)

Every reply carries its outcome in a `status` user property, and its payload carries data only:

```json
{"code": 400, "reason": "argumentMissing", "values": ["day"]}
{"code": 200, "reason": "success", "values": []}
```

- `code` — an HTTP-style number: 200, 400, 401, 403, 404, 409 or 500.
- `reason` — a camelCase code from one flat list. The client maps it to fixed text in its own
  language; nothing in English is sent.
- `values` — zero or more strings inserted into that text in order (`{0}`, `{1}`, ...): ids,
  versions, numbers, names the user gave, or *keys* the client turns into words. Never a password,
  token, raw exception text, SQL or server path.

Writers always send `values` (an empty array when there are none). Readers treat a missing or null
`values` as empty, and a missing or unknown `reason` by the numeric code alone.

A handler refuses a request by throwing `RpcStatusException` (unchecked), for example
`RpcStatusException.conflict("fragmentChanged", "42")`, or by returning
`Response.refusal(code, reason, values...)`.

### Reasons sent by mqtt-rpc itself (`Reasons`)

| Reason | Values | Meaning |
|---|---|---|
| `success` | — | Every successful reply |
| `requestUndecodable` | — | The request could not be read |
| `requestMissing` | — | The request was empty |
| `functionMissing` | — | The request named no function |
| `functionUnknown` | function | No handler for that function |
| `argumentMissing` | name | A required argument is missing |
| `argumentNull` | name | An argument that needs a value is null |
| `argumentWrongType` | name, expected kind, actual kind | Kinds: `string`, `integer`, `decimal`, `number`, `boolean`, `object`, `array`, `byteBuffer`, `byteArray`, `other` |
| `argumentOutOfRange` | name | Outside the range of its type |
| `argumentWrongSize` | name, expected bytes, actual bytes | Byte array of the wrong size |
| `argumentTooLarge` | name, maximum bytes, actual bytes | Byte array too large |
| `argumentInvalid` | name | An argument a handler found not valid |
| `tokenExpired` | — | The caller's token has expired |
| `unexpectedError` | reference | The server could not complete the request |

`unexpectedError`: when a handler throws an exception that is not an `RpcStatusException`, or
throws `RpcStatusException.unexpected(cause)`, the reply is 500 `unexpectedError` with the request's
correlation reference (its first 8 characters, as in the `corr=` of the log) as the value, and the
exception is logged on the server with the same reference. Its text is never sent.

Applications add their own reasons to the same flat list and document them with their clients.
