# Printers

## Which ones work

| Printer | Status |
|---|---|
| Mars 5 Ultra | **Tested**, on firmware V1.5.0 and V1.5.1 |
| Mars 5, Saturn 4, Saturn 4 Ultra | **Should work, not tested.** Another project reports that they speak the same protocol |
| Saturn 4 Ultra 16K | **Works for watching prints**, on firmware V1.5.7: connection, camera, temperature, past prints, layers and 3D, [reported by a user](https://github.com/jbrokosoftware/VatSide/issues/6). Uploading, starting, pausing and stopping are **not tried yet**, but [notes from a real one](https://github.com/alfiedennen/sdcp-saturn-4-ultra) show that it answers those commands |
| Mars 3, Mars 4 Ultra, Saturn 2, Saturn 3 Ultra, Jupiter SE | **Does not work yet.** They speak an older version of the protocol, over MQTT |
| Jupiter 2 | **Unknown** |
| Centauri Carbon | **Not a resin printer.** Uploads and starting a print are switched off, because others report that the start command crashes it |

That report is about a filament printer. On a real Saturn 4 Ultra 16K the same command works,
according to the notes above, and on a Mars 5 Ultra this app has started a print with it.

The app reads `.goo` files only, not `.ctb`.

## How VatSide finds a printer

Until a printer is set up, the page asks everyone on the network "are you a printer?" and
lists the ones that answer. It searches only then, or when you press **+**, **Find my printer**
or **Change its address**.

If yours is not in the list, type its IP address. VatSide checks that a printer answers there
before it saves it. Typing is needed when:

- the printer is on another network than VatSide, such as a separate one for smart devices
- VatSide runs in Docker without `network_mode: host`, which `compose.yaml` sets
- a firewall blocks the answers

VatSide then keeps trying that address while the printer is off. If the router gives the
printer a new one, search again from the Live tab, or reserve the address in your router.

To set the address yourself, use `PRINTER_IP`. The page then cannot change it. For more than
one, see [Several printers](using.md#several-printers).

The search is a UDP broadcast of `M99999` to port 3000, sent three times. The printer answers
with its name and model as JSON.

## Tried another printer?

Please [open an issue](https://github.com/jbrokosoftware/VatSide/issues), also when
everything simply works. Attach the report from Printer, Download a printer report. It
holds the version of VatSide, and two parts about the same moment and the same print:

- `shownOnPage`: the values that the page shows, in °C and milliseconds
- `sentByPrinter`: the values exactly as the printer sent them

They can differ. A Saturn 4 Ultra 16K sends a resin weight that is 1,000 times too high, for
example, and VatSide corrects it. To see if something is fixed, look at the page or at the
first part.

Names, addresses, file names and IDs are blanked out, but look through it before you post it.

Start with looking only: set `READ_ONLY=true`, and the app cannot change anything on the
printer. Before you start a print with the app for the first time, stand next to the
printer, with a small model.

## Adding a model

1. Add its name to `MODELS` in `src/support.js`, as the printer reports it.
2. Add its screen and plate size to `PRINTERS` in `demo/printer.js`. The tests then run
   against it, and `DEMO_PRINTER=name npm run demo` shows it.
3. If it sends something new, handle it in `src/model.js`. Add the report to
   `test/fixtures`, with a test.

The demo printers are built from recordings of a Mars 5 Ultra and from the sizes Elegoo
publishes. They show that the app copes with other screens. They do not prove that the
real printer behaves the same way.

For the older printers someone has to write an MQTT version of `src/sdcp.js`. The messages
inside are nearly the same.

## The protocol

The printer speaks SDCP V3, Elegoo's local protocol.

| Channel | Address | Used for |
|---|---|---|
| WebSocket | `ws://PRINTER:3030/websocket` | Status and commands |
| HTTP | `http://PRINTER:3030/media/...` | Thumbnails, time-lapses, print files |
| HTTP | `http://PRINTER:3030/uploadFile/upload` | Uploads, in pieces of 1 MB |
| RTSP | `rtsp://PRINTER:554/video` | Camera, UDP only |

| Command | Number | Used for |
|---|---|---|
| Status | 0 | Polled every 10 seconds |
| Attributes | 1 | Polled every minute |
| Start | 128 | Starting a print |
| Pause, Stop, Resume | 129, 130, 131 | Controls |
| Cancel upload | 255 | After a failed upload |
| List files | 258 | Files on the printer |
| Delete files | 259 | Deleting a file |
| History list, details | 320, 321 | Past prints |
| Video on or off | 386 | Camera |

What the Mars 5 Ultra does differently from what you might expect, seen on firmware
V1.5.0 and V1.5.1:

- It never answers an SDCP ping, so the app polls status to know it is alive.
- It reports only the LED temperature. Vat and chamber are missing.
- It says that it is on Wi-Fi, but not how strong the signal is.
- An idle printer still sends the last job's layer numbers.
- While printing, its record of the print already has an end time, which is a guess.
  The app reads the record again after the print ends.
- It reports "stopping" for a moment at the end of a normal print.
- Its camera viewer count can stick at the limit with nobody watching, so the app
  tries anyway.
- Its video timestamps run about 11 times too fast, so frames are timed on arrival.
- `RelaseFilmState` is misspelled in its data.
- Its own build size is wrong, so the app takes it from print records.
- It labels BMP thumbnails as text.
- Error 2 can also mean the vat is overfilled.
- After an upload it checks the file, and lists it with a long code before its name until it
  is done. For a file of 220 MB that took more than 10 seconds.

Seen by others on a Saturn 4 Ultra 16K, firmware V1.5.6:

- It refuses to start a print for about 15 seconds after an upload, as "busy".
- It stays at layer 0 for some minutes while it warms the vat.
- If the program that shows the camera ends without saying goodbye, the viewer count stays up
  until the printer is switched off and on. At two viewers the camera is stuck.
- Opening the camera during the first layers can block it while a time-lapse is on.
- Its record of a print can give the resin's weight 1,000 times too high (V1.5.7). It is the
  volume again in another unit, so it probably comes from the slicer, and other printers may
  show it too.

What VatSide does about these:

- After an upload it waits until the file has its own name, for up to 5 minutes.
- After an upload it asks again every 5 seconds, for up to 45 seconds. "Busy" means that
  nothing was started, so this cannot start a print twice.
- It says goodbye to the camera itself (`src/relay.js`), also when ffmpeg hangs or is killed,
  and when the app stops or crashes. Only a power cut, or a server that is killed outright,
  can still leave the camera open.
- On the Saturn 4 Ultra and the Saturn 4 Ultra 16K the camera stays off until layer 3 while a
  time-lapse is on.
- A weight that no resin can have is divided by 1,000.
