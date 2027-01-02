# How it works

JavaScript on Node.js 22 with no npm dependencies. ffmpeg decodes the camera. The
page is plain HTML, CSS and JavaScript modules, with no build step.

```
Browsers  <-- HTTP, live events -->  Node.js server  <-- WebSocket :3030 -->  Printers
                                          |          <-- HTTP :3030 -------  (files)
                                          +- ffmpeg  <-- RTSP :554, UDP ---  (camera)
```

The server holds one connection to each printer and shares it with every browser.

### Server

| File | Role |
|---|---|
| `src/server.js` | Web server, live updates, commands |
| `src/config.js` | Reads and checks environment variables |
| `src/fleet.js` | The list of printers: adding, changing and removing them, saved to disk |
| `src/machine.js` | One printer, with everything the app keeps for it |
| `src/printer.js` | A printer's state, print history, commands |
| `src/finder.js` | Searches the network for printers, and checks an address |
| `src/address.js` | Which addresses are accepted |
| `src/region.js` | Time zone and currency, saved to disk |
| `src/support.js` | What is known about each model, and the printer report |
| `src/temperatures.js` | Temperature history, saved to disk |
| `src/sdcp.js` | Connection to the printer |
| `src/link.js` | How good that connection is |
| `src/model.js` | Turns printer data into what the page shows |
| `src/readiness.js` | Temperature check |
| `src/files.js` | Files on the printer: listing, deleting, and passing on uploads |
| `src/queue.js` | A print that waits for the temperature |
| `src/pin.js` | The optional PIN for starting prints |
| `src/refusal.js` | Errors that explain why something was not done |
| `src/settings.js` | Saved temperature limits |
| `src/alerts.js` | What to say about one printer: its prints, and when it goes offline |
| `src/webhook.js` | Where messages go, shared by all printers |
| `src/camera.js` | Shares a camera stream through ffmpeg |
| `src/relay.js` | Stands between ffmpeg and the printer's camera, so the printer always hears a goodbye |
| `src/layers.js`, `src/goo.js` | Layer pictures and slicer details, read from the print file |
| `src/shapes.js` | Files in 3D: reading one at a time, and keeping them |
| `src/shape.js`, `src/shape-worker.js` | Builds the 3D view from single layers |
| `src/reader.js` | Finds single layers in a print file without reading all of it |
| `src/totals.js` | Totals over past prints |
| `src/static.js` | Loads and compresses the page's files at startup |

### Page

| File | Role |
|---|---|
| `public/index.html`, `style.css` | Structure and styles |
| `public/app.js`, `tabs.js` | Live updates, controls, tabs |
| `public/splash.js` | Shows the logo while the app opens |
| `public/*.svg` | The logo, for the page, browser tabs and phones. Drawn by `scripts/logo.js` |
| `public/viewer.js`, `camera.js`, `layer.js`, `model.js` | Camera, layer pictures and the 3D view |
| `public/job.js` | Current print |
| `public/climate.js`, `chart.js` | Temperature card, limits, chart |
| `public/prints.js`, `health.js` | Prints and Printer tabs |
| `public/alerts.js` | Notifications card and its dialog |
| `public/files.js` | List of files, deleting one, and uploads |
| `public/printed.js` | Which files were printed before |
| `public/file-model.js` | The dialog that shows a file in 3D |
| `public/start.js` | The dialog that starts a print, and the waiting print |
| `public/pin.js` | Setting the PIN |
| `public/region.js` | Setting the time zone and currency |
| `public/finder.js` | Finding a printer, or typing its address |
| `public/printers.js` | The printers' tabs, and naming, moving and removing one |
| `public/which.js` | Which printer the page shows. Every request about a printer names it |
| `public/info.js` | Info icons, such as the one beside the resin cost |
| `public/dom.js`, `format.js` | Shared helpers |

### Demo

| File | Role |
|---|---|
| `demo/index.js` | Starts the app with made-up printers (`npm run demo`) |
| `demo/printer.js` | A made-up printer, and the models it can be |
| `demo/models.js`, `slicer.js`, `render.js` | Three shapes, as formulas, turned into print files and pictures |
| `demo/camera/` | Drawn camera pictures, and the script that draws them |

### Logo

A V cut into layers, like a print: straight and solid at the top, where it hangs from the plate,
and more and more liquid towards the tip. `scripts/logo.js` draws it and holds its colours. To
change it, edit that file and run it. It writes every version, also the one inside `index.html`:

```bash
node scripts/logo.js
```

| File | Used for |
|---|---|
| `logo.svg` | The logo alone, without a background |
| `icon.svg` | The app's icon on a computer, and on phones |
| `icon-maskable.svg` | Phones that cut icons to a shape of their own, and the iPhone |
| `icon-monochrome.svg` | Android's themed icons |
| `favicon.svg` | Browser tabs. It has fewer layers, so it stays clear at 16 pixels |

### Saved files

In `DATA_DIR`:

| File | Holds |
|---|---|
| `printers.json` | The printers: `id`, address and name |
| `alerts.json`, `pin.json`, `region.json` | Settings that all printers share |
| `printers/ID/temperature.csv` | Temperature history |
| `printers/ID/settings.json` | Temperature limits |
| `printers/ID/queue.json` | The waiting print |
| `printers/ID/following.json` | What the notifications are keeping track of |
| `printers/ID/current-print.goo` | A copy of the file being printed, made when somebody opens the layer view |
| `printers/ID/shapes/` | Files in 3D, 1 or 2 MB each |

An older version, for one printer, kept these in `DATA_DIR` itself. They are moved at the first
start, and that printer is called `first`. Going back to such a version means moving them back.

### Docker image

The `Dockerfile` has three stages:

1. **Assets.** `scripts/assets.sh` downloads the font from npm, checks its SHA-256,
   and renders the PNG icons from the SVG ones. These files are binary, so they are
   made at build time and are not in this repository.
2. **Tested.** Runs the tests. If one fails, the build stops and nothing is deployed.
3. **Runtime.** Alpine with Node.js and ffmpeg. The app runs as the unprivileged
   `node` user, with a health check on `/healthz`.

The build needs internet access to Docker Hub, the Alpine mirrors and npm. The
running app does not.

## Design decisions

### Technical

| Decision | Why |
|---|---|
| JavaScript with no npm packages | Nothing to update or audit, and Node.js 22 already has WebSocket, fetch and a test runner. Rust would add a build toolchain for little gain, since ffmpeg does the heavy work |
| One shared connection to each printer | A printer accepts only a few clients |
| A folder for each printer | Nothing of one printer can end up with another, and removing one is deleting its folder |
| Every command names its printer | The page asks for a printer by `id`, never "the second one". If the list changes meanwhile, a tap is refused and never reaches another printer |
| Another printer is another page load | Nothing of the last printer can linger, such as an open dialog or its files |
| Server-sent events for live data | Data flows one way and browsers reconnect by themselves |
| Camera as single JPEG frames | Each browser asks for the next frame when it is ready, so a slow phone skips frames and does not lag behind |
| Camera off when nobody is watching | The printer allows two viewers, so one stays free for the Elegoo app |
| The app says goodbye to the camera, not ffmpeg | The printer counts a viewer that vanishes until it is switched off and on. ffmpeg vanishes when it is killed or the video stalls, and version 7.0.2 did it every time in our tests |
| The connection is judged by answers, drops and lost video | Printers do not report their Wi-Fi signal. Answers alone are not enough: a Mars 5 Ultra that lost a fifth of its video still answered in 0.1 s |
| The search runs only when someone asks | It sends a question to every device on the network |
| Host networking in Docker | The printer sends video back over UDP to ports on the host, and a search does not get out of Docker's own network |
| Fixed UDP port range | Keeps a firewall rule small, for a printer on another network |
| Layer pictures from the print file | The printer offers no picture of the current layer. The file is copied once per print, about 30 seconds for 90 MB, and only the current one is kept |
| 3D view from a part of the file | The layers are stacked into a block of 0.43 mm cubes, 1 or 2 MB to send, and one layer in nine is enough for that. A layer says how high it is, so the app guesses where one is in the file, reads a little there and looks which one it found. That is about a fifth of the file: half a minute instead of minutes over weak Wi-Fi. The browser's graphics card draws the block directly, so there is no 3D library. Finer details are lost |
| Every 3D view is kept | It depends only on the file, so it is made once. An upload passes through this server, so its view is made then, without asking the printer. The newest 60 are kept |
| Damaged or unknown layers are refused | Each layer's checksum and pixel count are checked. No picture is better than a wrong one |
| Temperature history in one text file | One line a minute is about 11 MB a year, so it needs no database. Damaged lines are skipped, and old ones are removed at startup |
| The chart has three colours | The room, the UV light and the light cooling down share one sensor. One line would look like the room jumping 13 °C at every print |
| Uploads pass through this server | The printer wants a checksum of the whole file with its first piece. The page sends pieces of 8 MB, so a proxy's time limit does not cut off a slow phone |
| The file being printed cannot be deleted | The printer reads it during the whole print. If the app cannot tell which file that is, it deletes none until the print ends |
| A waiting print is taken off the list before it starts | If the connection fails halfway, it may not start, but it can never start twice |
| A person confirms the plate, not the camera | A small print can hang above the picture, and a wrong guess can break the screen |
| An open page reloads itself after an update | Phones keep a page open for days, and an old page may not fit the new server. It waits while a dialog, full screen or an upload is open |
| Tests run inside the image build | A version with a failing test never replaces the one that is running |

### Interface

- **Dark only.** Dark grey surfaces, lighter as they rise. No brown or amber.
- **One main thing per screen.** Temperature leads when the printer is idle, and
  progress leads while it prints.
- **Colour has one meaning.** Blue is progress. Green, yellow and red are status only,
  and always come with words. The logo is the one other thing that is red.
- **The progress bar moves like liquid resin** while printing and goes flat when
  paused.
- **Print, Pause and Stop ask first.** Nothing is sent to the printer until you confirm.
  Resume needs one tap.
- **Stop looks different from Pause** in shape as well as colour.
- **The splash shows once.** The logo builds up in about a second when the app opens, not on a reload
  or when switching printers, and not when the device asks for less motion.
- **Only problems get a label.** There is no permanent "Connected" badge, and an idle printer's
  tab shows only its name.
- **Honest readings.** While printing, the page does not guess the room temperature. When the temperature cannot be trusted afterwards, the page says
  "Cannot tell yet" and when to check again.
- **Phone first.** Touch targets are 44 px or larger, with tabs at the bottom. Wide
  screens use two columns.
- **Font served locally**, so the page works without internet.

## Tests

```bash
npm test
```

They use Node's built-in runner and need no printer, ffmpeg or internet.

| File | Covers |
|---|---|
| `test/model.test.js` | Print states, progress and past prints, against data recorded from real printers |
| `test/readiness.test.js` | Every colour limit, a warm LED, and readings from before a print |
| `test/temperatures.test.js` | Keeping history across restarts, damaged files, long ranges |
| `test/static.test.js` | Noticing that the page's files have changed |
| `test/settings.test.js` | Refusing bad limits, saving, and recovering from a damaged file |
| `test/alerts.test.js` | Which messages are sent and when, their format, naming one of several printers, restarts, retries, and keeping the webhook address secret |
| `test/files.test.js` | File names, uploads in pieces, refused and broken uploads, a slow check, and deleting, against a small fake printer |
| `test/queue.test.js` | When a waiting print starts, waits or is cancelled, restarts, and never starting twice |
| `test/region.test.js` | Time zone and currency: saving, refusing nonsense, and what the server's settings do |
| `test/pin.test.js` | Setting, changing and guessing the PIN |
| `test/setup.test.js` | The whole app: finding two printers, keeping them apart, naming and removing them, starting and deleting on the right one, why there is no camera picture, a file in 3D before and during its print, `PRINTER_IP`, and moving the data of an older version |
| `test/finder.test.js` | Searching, reading the answers, and which addresses are accepted |
| `test/camera.test.js` | Cutting the video stream into whole frames, noticing lost video, and switching the camera off |
| `test/link.test.js` | Judging the connection by answers, drops and lost video, and a printer that goes silent |
| `test/relay.test.js` | Saying goodbye to the printer's camera, whatever ffmpeg does |
| `test/goo.test.js` | Decoding layers, refusing damaged ones, showing a layer during the copy |
| `test/shape.test.js` | Stacking layers into the 3D view |
| `test/shapes.test.js` | Finding layers in files of all kinds, reading only a part, keeping the result, and one file at a time |
| `test/totals.test.js` | Resin, cost and slicer accuracy |
| `test/printed.test.js` | Which files were printed before, are only half done, or are new under an old name |
| `test/demo.test.js` | Connecting, listing and deleting files, starting, pausing and stopping, against each demo printer, and one that is busy after an upload |
| `test/notice.test.js` | The license notice in every code file |
| `test/logo.test.js` | Every version of the logo is the one the script draws |
| `test/mark.test.js` | Marking a picture without changing what is drawn |
| `test/support.test.js` | Known models, and keeping private details out of a printer report |

`test/fixtures/mars5ultra.json` holds what real Mars 5 Ultra printers sent.
