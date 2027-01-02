# HTTP API

Everything is JSON unless noted. Temperatures are in °C and times are milliseconds
since 1970. Errors look like `{ "error": "message" }`.

## Which printer

`GET /api/printers` lists the printers with their `id`. Add `?printer=ID` to any request in the
second table. Without it, a `GET` is about the first printer. A `POST` is too if there is only
one, and is refused with 400 if there are several, so a script can never stop the wrong print.
An `id` that is not set up any more gives 404.

## The app

| Method and path | Returns |
|---|---|
| `GET /api/printers` | `printers`, in the order of the tabs: `id`, `name`, `address`, `connected`, `phase`, `percent` (null when not printing) and `problem` |
| `POST /api/printers` | Adds the printer at `address`, with an optional `name`, if one answers there. Returns it like the list does. Refused when `PRINTER_IP` is set |
| `POST /api/printers/find` | Searches the network for about 4 seconds. `printers`, a list of `address`, `name`, `model` and `support` (`tested`, `watching`, `expected`, `unknown` or `filament`) |
| `POST /api/region` | Saves `timeZone`, such as `Europe/Berlin`, and `currency`, such as `EUR`. Anything left out is kept |
| `POST /api/alerts` | Saves `webhook`, `discordId` (text, not a number), `offlineMinutes` and `events` (`finished`, `failed`, `stopped`, `paused`, `ready`, `queued` and `offline`, each true or false). Anything left out is kept. Send `null` to remove `webhook` or `discordId` |
| `POST /api/alerts/test` | Sends a test message with `webhook` and `discordId`, or with the saved ones if they are left out |
| `POST /api/pin` | Sets the PIN to `next`, or removes it with `null`. Needs `current` if there is one |
| `GET /healthz` | `{ "ok": true }` when the server is running, even if the printers are off |

## One printer

| Method and path | Returns |
|---|---|
| `GET /api/state` | Current state, with its `id` and `name` |
| `GET /api/events` | The same state as server-sent events, plus `printers` (as in the list), `queue` (`waiting` and `notice`, or null), `upload`, `readOnly`, `timeZone`, `currency`, `alerts` (`configured`, `offlineMinutes`, `discordId`, `events`), `pinSet`, `printersFixed` and `version` (another one after an update of the page). Sent on connect and on every change. If the printer has been removed, it is about the first one: compare the `id` |
| `POST /api/printer` | Changes its `name` (`null` for the printer's own) or its `address`. Anything left out is kept. A new address is refused when `PRINTER_IP` is set |
| `POST /api/printer/remove` | Removes it from the app, and **deletes its temperature history and limits** |
| `GET /api/temperature?days=N` | `points`, a list of `[time, average, lowest, highest, kind]` for the last `N` days (1 if left out), and `stepMs`, the time each point covers. `kind` is 0 while the UV light is at work, 1 for a room reading and 2 while the light cools down. Up to a day has every reading, one a minute |
| `GET /api/history` | `tasks` (newest first) and `totals`. `known` is false until the printer has told them |
| `GET /api/settings` | `current` and `defaults` |
| `POST /api/settings` | Saves all five limits: `redBelow`, `greenFrom`, `greenTo`, `redAbove`, `sensorOffset` |
| `GET /api/camera/frame?after=N` | Next JPEG after frame `N`, with its number in `X-Frame-Number`. 204 if none arrives within 15 seconds. Asking turns the camera on |
| `GET /api/layer` | PNG of the current layer, or 202 with `progress` (0 to 1) while the print file is being copied |
| `GET /api/shape` | The current print in 3D: one byte per cube, 0 to 255 for how full it is, row by row from the plate up. `X-Shape` has the layout as JSON. 202 with `stage` and `progress` until it is ready: `reading` the file from the printer, or `waiting` while it reads another one. Ask again about once a second |
| `GET /api/tasks/{id}/thumbnail` | BMP picture of a past print |
| `GET /api/tasks/{id}/timelapse` | MP4 video, with range requests for seeking |
| `GET /api/files` | `files` on the printer, newest first, with what the slicer noted: `layers`, `estimatedMs`, `resinMl` and more |
| `GET /api/files/preview?name=F` | PNG picture of a file |
| `GET /api/files/shape?name=F` | A file in 3D, in the same form as `/api/shape` |
| `POST /api/files?name=F` | Sends a `.goo` file to the printer. The body is the file, with `Content-Type: application/octet-stream`. For a file in pieces, add `size` (of the whole file) and `offset` to each. It answers when the printer has the file and has checked it, or with 504 if that takes more than 5 minutes |
| `POST /api/files/delete` | **Deletes `file` from the printer at once.** Only the page asks for confirmation. Refused with 409 for the file being printed, for one that is waiting to be printed, during an upload, just after a start, and while the printer is busy with something other than a print |
| `POST /api/print/start` | **Starts a real print.** `file`, `plateClear` (must be true: you checked the plate), `when` (`now`, or `green` to start when the temperature is green, which is right away if it already is) and `pin` if one is set. Just after an upload the printer is busy, so this can take up to a minute. Answers `waiting`: true if the print is waiting for the temperature |
| `POST /api/print/unqueue` | Cancels the waiting print, or clears the notice about it |
| `POST /api/print/pause`, `/resume`, `/stop` | `{ "ok": true }`. **These act on the real printer at once.** Only the page asks for confirmation |
| `GET /api/report` | For bug reports, without names, addresses and IDs: the `version` of VatSide, `shownOnPage` (as in the state, with `lastPrint` as in the history) and `sentByPrinter` (`attributes`, `status` and the same print, as the printer sent them) |

Other `POST` requests need `Content-Type: application/json`. They return 403 from another
website, when `READ_ONLY` is on or for a wrong PIN, 409 when it cannot be done now, and
429 after too many wrong PINs.

Try it safely against the demo printers first: `npm run demo`.

## Examples

To upload to one of several printers:

```bash
curl -H 'Content-Type: application/octet-stream' --data-binary @model.goo \
  'http://localhost:8420/api/files?name=model.goo&printer=ID'
```

To read the state:

```bash
curl http://localhost:8420/api/state
```

```json
{
  "id": "first",
  "name": "Mars 5 Ultra",
  "connected": true,
  "phase": "idle",
  "active": false,
  "can": { "pause": false, "resume": false, "stop": false },
  "job": null,
  "link": { "quality": "good", "answerMs": 42, "videoLost": null, "drops": 0, "since": 1798848000000 },
  "temperature": { "led": 25.4, "vat": null, "chamber": null },
  "readiness": {
    "level": "good", "cause": null, "basis": "now", "celsius": 25.4,
    "preferred": [25, 30], "limits": [20, 35]
  }
}
```

`link` is the connection to the printer, also while it is offline. `quality` is `good`, `fair`, `weak`, or null
before the first answer. `answerMs` is the usual time it takes to answer (null if it does not),
`videoLost` the packets of camera video lost per second, from the last minute that someone watched (null after
an hour without a viewer; the picture is damaged from about 1), and `drops` how often it was lost since `since`, a day ago at most.

The example is shortened. The full reply also has printer details, film use and
errors.
