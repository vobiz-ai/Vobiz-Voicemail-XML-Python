# Reference: Voicemail recording system with VobizXML

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

A caller dials your Vobiz number. Vobiz requests the Answer URL on your application, which is this app's `POST /answer`. The app returns XML: a `<Speak>` greeting, then a `<Record>` element carrying both callback URLs.

Recording begins after the beep and ends when one of three things happens — the caller presses `*` (`finishOnKey`), stays silent for five seconds (`timeout`), or reaches sixty seconds (`maxLength`). At that point Vobiz requests the `action` URL, `/voicemail-done`. Because the element sets `redirect="true"`, Vobiz executes the XML that handler returns, which is how the caller hears the "thank you for your message" confirmation before hangup.

Separately, once the MP3 has been finalized, Vobiz posts to the `callbackUrl`, `/voicemail-file`. This is the request that carries the definitive recording URL and final duration. The handler looks up the existing voicemail by `CallUUID` and updates its `record_url`.

```
Caller dials your Vobiz number
        │
        ▼
POST /answer
  └── <Speak> greeting: "Leave a message after the beep. Press star when finished."
        └── <Record maxLength="60" timeout="5" finishOnKey="*"
                    playBeep="true" fileFormat="mp3" redirect="true">
              │
              ├── action ──────────► POST /voicemail-done   (recording stopped)
              │                        ├── store.save(CallUUID, From, duration, url)
              │                        └── returns XML: <Speak> thanks → <Hangup/>
              │
              └── callbackUrl ─────► POST /voicemail-file   (MP3 finalized)
                                       ├── store.update_url(CallUUID, RecordUrl)
                                       └── returns "OK"  (no XML — call is over)
        │
        ▼
POST /hangup   (call ended — logged)

Your app reads:  GET /voicemails · GET /voicemails/{id} · GET /voicemails/stats
                 PATCH /voicemails/{id}/read · DELETE /voicemails/{id}
```

The two callbacks are independent HTTP requests. `/voicemail-done` is on the call's critical path — the caller is still on the line waiting for its XML response, so keep it fast. `/voicemail-file` is off the critical path; the call has already ended, and its response body is not interpreted as XML. Anything slow — downloading the audio, transcribing, uploading to object storage, sending email — belongs there.

## Architecture

| File | Responsibility |
| --- | --- |
| `server.py` | FastAPI application. Defines the two Vobiz webhook handlers, the `/hangup` and `/health` endpoints, the voicemail management API, ngrok tunnel bootstrap, and the `main()` entry point that resolves `BASE_URL` before starting uvicorn. |
| `voicemail_store.py` | `Voicemail` dataclass and the in-memory `VoicemailStore`. Holds two dictionaries — `id → Voicemail` and `call_uuid → id` — so the file-ready callback can find the record created by the action callback. Provides `save`, `update_url`, `get`, `list_all`, `mark_read`, `delete`, and `stats`. |
| `requirements.txt` | Pinned dependencies. |
| `.env.example` | Template for local configuration; copy to `.env`. |
| `.gitignore` | Excludes `.env`, virtualenvs, logs, and key material from version control. |
| `LICENSE` | MIT licence text. |

Two implementation details are worth knowing before you read the code. First, `GET /voicemails/stats` is declared *above* `GET /voicemails/{vm_id}`; FastAPI matches routes in declaration order, so the literal path has to come first or `stats` would be captured as an ID. Second, `BASE_URL` is a module-level global assigned inside `main()`, which is why the XML templates can interpolate the public URL at request time.

## Running it

```bash
source .venv/bin/activate
python server.py
```

On startup you should see the banner, with the tunnel URL if ngrok is in use:

```
2026-01-01 10:00:00 [INFO] ngrok tunnel: https://<subdomain>.ngrok-free.app
2026-01-01 10:00:00 [INFO] ============================================================
2026-01-01 10:00:00 [INFO]   02 — Voicemail
2026-01-01 10:00:00 [INFO]   Answer URL     : https://<subdomain>.ngrok-free.app/answer
2026-01-01 10:00:00 [INFO]   Hangup URL     : https://<subdomain>.ngrok-free.app/hangup
2026-01-01 10:00:00 [INFO]   List voicemails: GET https://<subdomain>.ngrok-free.app/voicemails
2026-01-01 10:00:00 [INFO]   Stats          : GET https://<subdomain>.ngrok-free.app/voicemails/stats
2026-01-01 10:00:00 [INFO] ============================================================
```

Confirm the app is up:

```bash
curl -s http://localhost:8000/health
# {"status":"ok","base_url":"https://...","example":"02_voicemail","total":0,"unread":0,"read":0}
```

Now call your Vobiz number, listen for the beep, leave a message, and press `*`. Watch the log — you should see three lines, in this order:

```
[INFO] Incoming call — CallUUID=..., From=+15550003333
[INFO] Voicemail saved — id=..., From=+15550003333, Duration=12s, Reason=FinishedOnKey, URL=...
[INFO] Voicemail MP3 ready — CallUUID=..., Duration=12s, URL=https://.../....mp3
```

The third line may arrive a moment after the caller has already hung up. That gap is the whole reason the second callback exists.

Then read the mailbox back:

```bash
curl -s http://localhost:8000/voicemails | python -m json.tool
curl -s http://localhost:8000/voicemails/stats
curl -s -X PATCH http://localhost:8000/voicemails/<id>/read
curl -s -X DELETE http://localhost:8000/voicemails/<id>
```

FastAPI's interactive docs are available at `http://localhost:8000/docs` if you would rather click through the management API.

You can also exercise the webhooks without placing a call:

```bash
curl -s -X POST http://localhost:8000/answer \
  -d 'CallUUID=test-uuid-1' -d 'From=+15550003333'

curl -s -X POST http://localhost:8000/voicemail-done \
  -d 'CallUUID=test-uuid-1' -d 'From=+15550003333' \
  -d 'RecordingDuration=12' -d 'RecordingEndReason=FinishedOnKey'

curl -s -X POST http://localhost:8000/voicemail-file \
  -d 'CallUUID=test-uuid-1' -d 'RecordingDuration=12' \
  -d 'RecordUrl=https://example.com/recording.mp3'
```

## Reference

### HTTP endpoints

**Called by Vobiz**

| Method | Path | Returns | Description |
| --- | --- | --- | --- |
| `POST` | `/answer` | XML | Answer URL. Speaks the greeting and returns the `<Record>` element that starts the voicemail. |
| `POST` | `/voicemail-done` | XML | The `<Record>` `action` URL. Fires when recording stops. Creates the voicemail record, then returns the confirmation XML the caller hears. |
| `POST` | `/voicemail-file` | `OK` | The `<Record>` `callbackUrl`. Fires when the MP3 is finalized. Updates the stored recording URL. Plain-text response — the call has already ended. |
| `POST` | `/hangup` | `OK` | Hangup URL. Logs `CallUUID` and `Duration`. |

**Called by your application**

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/voicemails` | All voicemails as JSON, newest first. |
| `GET` | `/voicemails/{id}` | One voicemail. `404` if unknown. |
| `GET` | `/voicemails/stats` | `{"total", "unread", "read"}`. |
| `PATCH` | `/voicemails/{id}/read` | Marks one voicemail read. `404` if unknown. |
| `DELETE` | `/voicemails/{id}` | Removes one voicemail from the store. `404` if unknown. |
| `GET` | `/health` | Liveness plus the resolved `base_url` and the store counts. |

### Voicemail JSON shape

```json
{
  "id": "0f5d8c2e-....",
  "call_uuid": "....",
  "from": "+15550003333",
  "duration_secs": 12,
  "record_url": "https://.../....mp3",
  "timestamp": "2026-01-01T10:00:00.000000",
  "is_read": false,
  "transcription": null
}
```

### XML elements used

| Element | Where | Notes |
| --- | --- | --- |
| [`<Speak>`](https://www.vobiz.ai/docs/xml/speak) | `/answer`, `/voicemail-done` | Text-to-speech. Both uses set `voice="WOMAN"` and `language="en-US"`. |
| [`<Record>`](https://www.vobiz.ai/docs/xml/record) | `/answer` | Captures the caller's message. Attributes used below. |
| [`<Hangup>`](https://www.vobiz.ai/docs/xml/hangup) | `/answer`, `/voicemail-done` | Ends the call. |

### `<Record>` attributes set by this example

| Attribute | Value here | Meaning |
| --- | --- | --- |
| `action` | `{BASE_URL}/voicemail-done` | URL requested for the recording event. |
| `method` | `POST` | HTTP method for the action request. |
| `maxLength` | `60` | Hard ceiling on recording length, in seconds. Ending here reports `RecordingEndReason=maxLength`. Raise it if callers are being cut off. |
| `timeout` | `5` | Maximum *silence* before the recording ends — not a total duration cap. Ending here reports `RecordingEndReason=RecordingTimeout`. Five seconds is deliberately tight; loosen it if callers pause to think. |
| `finishOnKey` | `*` | Only `*` stops the recording. The platform default is any of `1234567890*#`, so narrowing it here means digits pressed mid-message do not cut the caller off. Ending here reports `RecordingEndReason=FinishedOnKey`. |
| `playBeep` | `true` | Plays a beep before recording starts. |
| `fileFormat` | `mp3` | Output format. `wav` is the alternative. |
| `redirect` | `true` | Vobiz executes the XML returned by `action`. This is what lets `/voicemail-done` speak the confirmation and hang up. With `false`, the action response would be ignored for call control. |
| `callbackUrl` | `{BASE_URL}/voicemail-file` | URL that receives `Event=RecordStop` once the file is ready. |

### The two-callback lifecycle

This is the part worth reading twice.

| | `action` → `/voicemail-done` | `callbackUrl` → `/voicemail-file` |
| --- | --- | --- |
| Fires when | The recording event begins/stops on the call | The recording file has been finalized |
| Caller state | Still on the line, waiting | Call has ended |
| Response is used for call control | Yes, because `redirect="true"` | No |
| Reliably carries | `CallUUID`, `RecordingID`, standard call parameters | `Event=RecordStop`, `RecordingID`, `RecordFile` / `RecordUrl`, `RecordingDuration`, `RecordingDurationMs`, `RecordingStartMs`, `RecordingEndMs`, `RecordingEndReason` |
| Right work to do here | Correlate by `RecordingID` / `CallUUID`, write a row, answer fast | Download the audio, transcribe, upload to storage, notify |

The rule that follows: **treat the file-ready callback as the source of truth for the recording URL.** Other recording fields may be absent or incomplete in the action request, and it is not proof the file is downloadable. That is precisely why `VoicemailStore` maintains a `call_uuid → id` index — `/voicemail-done` creates the record with whatever it has, and `/voicemail-file` calls `update_url()` to overwrite `record_url` with the definitive value.

One naming detail to carry into your own code: the completed-recording callback may return the file location under `RecordFile` or under `RecordUrl`. This example reads `RecordUrl`; if you see an empty URL after the file-ready callback, read both keys and take whichever is populated.

`RecordingEndReason` values you can expect: `RecordingTimeout` (silence hit `timeout`), `maxLength` (hit the length ceiling), `FinishedOnKey` (caller pressed `*`), `HungUp` (caller hung up).

Further reading: [Record element reference](https://www.vobiz.ai/docs/xml/record) · [Record a voicemail](https://www.vobiz.ai/docs/xml/record/record-a-voicemail) · [Download a recording](https://www.vobiz.ai/docs/recording/download-recording) · [List all recordings](https://www.vobiz.ai/docs/recording/list-all-recordings)
