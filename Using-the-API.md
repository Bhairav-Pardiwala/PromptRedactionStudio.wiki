# Using the API

Everything the web app does, it does through a small JSON API on the same address. A script,
a notebook or your own application can call it directly: redact text or whole files, send
the safe version to a model, and restore the reply.

The API runs on the same server as the web app, <http://127.0.0.1:8000> by default. While no
API key is set, interactive documentation for every route is at
<http://127.0.0.1:8000/docs>, where you can try calls in the browser.

> **Documents and batches are new.** The `/api/documents/…` routes, batches, suggestions and
> un-redacting described below are on `main` and ship in the next release after 1.1.0.
> Release 1.1.0 and its Docker image do not have them. Text redaction (`/api/redact`,
> `/api/restore`) works in every version.

## Before you start

- **Authentication.** Most installs have none, so there is nothing to send. If your
  administrator set an API key, send it on every call as the header
  `X-Redaction-Key: <the key>`. A missing or wrong key gets `401`.
- **Everything is JSON.** Requests are `POST` with `Content-Type: application/json`. Files
  travel as base64 inside the JSON; there is no multipart upload.
- **Errors** come back as `{"detail": "…"}` with a readable message: `400` for something you
  can fix, `503` when the chosen engine's model is not installed.

## Text: redact, then restore

```bash
curl -X POST http://127.0.0.1:8000/api/redact \
  -H "Content-Type: application/json" \
  -d '{"text": "Please send Jane Doe a refund for card 4111 1111 1111 1111 and reply to jane.doe@example.com."}'
```

The response, trimmed to the parts you need:

```json
{
  "session_id": "wItW2Byi5zAf9FpVbVLAsw",
  "redacted_text": "Please send <PERSON_1> a refund for card <CREDIT_CARD_1> and reply to <EMAIL_ADDRESS_1>.",
  "mapping": {
    "<PERSON_1>": "Jane Doe",
    "<CREDIT_CARD_1>": "4111 1111 1111 1111",
    "<EMAIL_ADDRESS_1>": "jane.doe@example.com"
  }
}
```

Send `redacted_text` to the model. Then pass its reply to `/api/restore` with the same
`session_id`:

```bash
curl -X POST http://127.0.0.1:8000/api/restore \
  -H "Content-Type: application/json" \
  -d '{"text": "Done - I emailed <PERSON_1>.", "session_id": "wItW2Byi5zAf9FpVbVLAsw"}'
```

The reply comes back as `restored_text`. `not_found` lists any token the model never
repeated, so nothing goes missing silently.

### Keeping the mapping yourself

Add `"store_session": false` to a redact call, and the server keeps nothing: `session_id`
comes back `null`, but you still get the full `mapping`. To restore, replace each token in the
reply with its value, longest token first so `<PERSON_10>` is not caught by `<PERSON_1>`.
The desktop app works this way. It is the better choice when the server is shared, or when it
may restart before you restore.

## Documents

`POST /api/documents/redact` takes a file as `filename` plus `content_base64`, alongside every
option `/api/redact` takes. The extension picks the format: `.docx`, `.xlsx`, `.pdf`, `.txt`,
`.md` or `.csv`, up to 10 MB each. The response carries the redacted file, in the same format
(a PDF comes back as `.txt`), with a `filename` for it:

| Field | What it is |
|---|---|
| `content_base64`, `filename`, `media_type` | the redacted file |
| `session_id` | for restoring, and for adding more files to the same batch |
| `mapping` | the tokens this file uses, and what each stands for |
| `findings` | every detection, each with a `location` such as `Paragraph 3` or `Customers!B4` |
| `warnings` | anything not checked (images, charts, pivot caches), or a PDF's lost layout |
| `suggestions` | words left in the redacted file, most likely names and IDs first (see below) |

### A batch of files with one set of tokens

Pass the `session_id` from the first file with every later file. They all share one set of
tokens: someone who is `<PERSON_1>` in the complaint letter is `<PERSON_1>` in the ticket
export too. A value found in one file is also redacted in the others, even where the model
misses it there. You can add files to a batch at any time until it expires.

```python
import base64
import pathlib

import requests

API = "http://127.0.0.1:8000"
HEADERS = {}  # {"X-Redaction-Key": "..."} if your instance has a key
OPTIONS = {"engine": "spacy_lg", "score_threshold": 0.35}


def redact_file(path, session_id=None):
    body = {
        **OPTIONS,
        "filename": path.name,
        "content_base64": base64.b64encode(path.read_bytes()).decode(),
        "session_id": session_id,
    }
    r = requests.post(f"{API}/api/documents/redact", json=body, headers=HEADERS)
    r.raise_for_status()
    return r.json()


out = pathlib.Path("redacted")
out.mkdir(exist_ok=True)
session_id = None
for path in [pathlib.Path("complaint.docx"), pathlib.Path("support-tickets.csv")]:
    result = redact_file(path, session_id)
    session_id = result["session_id"]           # every later file joins this batch
    (out / result["filename"]).write_bytes(base64.b64decode(result["content_base64"]))
    print(result["filename"], len(result["items"]), "redacted")
```

Send the files **one after another**, as above. Sending them in parallel still gives one
token per value, but the order they land in decides who becomes `<PERSON_1>`, so the
numbering can change from run to run.

### Restoring a reply, or a file the model edited

One restore covers the whole batch: use the batch's `session_id` for everything.

```python
reply = "Thanks, I have written to <PERSON_1> and copied <EMAIL_ADDRESS_1>."
r = requests.post(f"{API}/api/restore", json={"text": reply, "session_id": session_id}, headers=HEADERS)
print(r.json()["restored_text"])

edited = out / "support-tickets.redacted.csv"   # or a file the model handed back
r = requests.post(f"{API}/api/documents/restore", headers=HEADERS, json={
    "filename": edited.name,
    "content_base64": base64.b64encode(edited.read_bytes()).decode(),
    "session_id": session_id,
})
restored = r.json()
(out / restored["filename"]).write_bytes(base64.b64decode(restored["content_base64"]))
```

## Catching what the model missed, and letting things through

Both are request options, so re-send the files with them. Files sent into the same batch
keep every token they already had.

- **Redact a word or phrase it missed:** add a deny-list recognizer. Matching is whole-word
  and case-insensitive, and every copy is redacted.

  ```json
  "custom_recognizers": [
    {"name": "missed", "entity": "PERSON", "kind": "deny_list", "deny_list": ["Elena Sample", "ACME-99120"]}
  ]
  ```

- **Stop redacting a value** (the web app's ↺ button): put the exact value in `allow_list`.
  That value is left readable, and every other token keeps its number.

  ```json
  "allow_list": ["Acme Support"]
  ```

- **Find candidates:** each redacted file's `suggestions` list the words still left in it,
  minus articles, auxiliary verbs, prepositions, conjunctions and pronouns. Capitalised words
  and words with digits come first, since that is where names and IDs are. Each suggestion
  has a `term`, a `count`, and up to three `contexts` (`before` / `match` / `after`) showing
  where it appears. The contexts are cut from the redacted text, so anything already
  redacted shows as its token.

## Things worth knowing

- **Sessions live in the server's memory.** A session lasts an hour from its last use, and
  the server holds at most 200. Restarting the server forgets all of them. If you run more
  than one server process or replica, send a batch's calls to the same one: another process
  has never seen it. When a session is gone, you get a `400` saying so. Redact again, or keep
  the mapping yourself (`store_session: false`) if that matters.
- **Drop a batch when you are done:** `DELETE /api/sessions/{session_id}`. It is the same
  "forget this mapping" the web app's *Clear stored mappings* button sends.
- **Use one AES key per batch.** With the `encrypt` operator, every file in a batch must use
  the same key; a different one is refused with a `400`.
- **No zip from the API.** *Download all* in the web app builds its zip in the browser; the
  API returns one file per call.
- **Central settings:** `GET /api/policy` returns the options your administrator wants
  clients to use. Pass them along with your calls if you want to match everyone else. See
  [For IT Administrators](For-IT-Administrators).

For every route, field and operator parameter, see the
[API section of the technical guide](https://github.com/Bhairav-Pardiwala/PromptRedactionStudio/blob/main/docs/GUIDE.md#api).
