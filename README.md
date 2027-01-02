![VatSide](docs/images/banner.png)

# VatSide: self-hosted monitor for Elegoo resin 3D printers

Watch and control your Elegoo resin printers (MSLA) from a phone or a PC: live camera, a 3D view
of the print, uploads, temperature check, time-lapses and notifications. VatSide is a small
web app that you host yourself. It talks to the printers over your own network, using Elegoo's
SDCP protocol, with no cloud and no account.

![The Live tab with two printers: camera, progress and temperature history](docs/images/live.png)

> **Tested on a Mars 5 Ultra.** A user [reports](https://github.com/jbrokosoftware/VatSide/issues/6) that
> watching prints works on a Saturn 4 Ultra 16K too. Uploading and controlling a print have not been
> tried there yet. The Mars 5, Saturn 4 and Saturn 4 Ultra should work, but nobody has tried them.
> If you have one, [please tell us how it goes](docs/printers.md).

## What it does

- **Live camera**, with full screen and photos
- **Prints in 3D**, read from the print file. Look at any file before you print it, and during a print see what is done, the current layer, and what is still to come
- **Temperature check** in green, yellow or red, with up to a year of history
- **Upload, print and delete files.** Each one says whether it was printed before. A print can wait until the room is warm enough
- **More than one printer.** Each has a tab with its name and progress, and its own history and limits
- **Past prints** with time, resin, cost, time-lapse and why one failed
- **Connection check**: how fast the printer answers, how much video gets lost and how often the printer was lost, for printers with weak Wi-Fi
- **Notifications** through Discord, Slack, Home Assistant or any other webhook
- **An [HTTP API](docs/api.md)** for your own scripts

| 3D | Layer |
|---|---|
| ![The print in 3D](docs/images/3d.png) | ![The layer being printed](docs/images/layer.png) |

| Prints | Phone |
|---|---|
| ![Files and past prints](docs/images/prints.png) | ![On a phone, with the room warm enough to print](docs/images/phone.png) |

| A file in 3D, before printing it | Adding a printer |
|---|---|
| ![A file from the list in 3D, with three chess rooks on the build plate](docs/images/file-3d.png) | ![The search lists the printers on the network, and marks the ones already added](docs/images/add-printer.png) |

The pictures show the demo printers, which are made up.

## Try it without a printer

With [Node.js](https://nodejs.org) 22 or newer:

```bash
git clone https://github.com/jbrokosoftware/VatSide
cd VatSide
npm run demo
```

Open http://localhost:8420. There are two printers, and one is printing. You can pause, stop
and start prints. Nothing is real.

| Variable | Choices |
|---|---|
| `DEMO_PRINTER` | `mars-5-ultra`, `mars-5`, `saturn-4-ultra`, `saturn-4-ultra-16k`. One, or several with commas |
| `DEMO_STATE` | `printing`, `idle`, or `new` to try finding the printers |
| `DEMO_LAYER_SECONDS` | Seconds per layer, `1` if left out |

## Install

You need a computer that is always on, with Docker on Linux, on the same network as the
printer.

1. Get the code and start it:

   ```bash
   git clone https://github.com/jbrokosoftware/VatSide
   cd VatSide
   docker compose up -d --build
   ```

2. Open `http://ADDRESS-OF-THAT-COMPUTER:8420`. It searches your network for the printer.
   Press **Use** next to yours.
3. If it finds nothing, type the printer's IP address. The printer shows it on its screen, in
   the network settings.
4. Reserve that address for the printer in your router, so it does not change.
5. Another printer? Press **+** beside its name at the top. See
   [Several printers](docs/using.md#several-printers).

To update, run `git pull && docker compose up -d --build`. Your settings and history are
kept, a running print is not affected, and open pages reload by themselves.

Docker Desktop on Windows and Mac handles the network differently, so the search and the
camera may not work there. [Run it without Docker](#without-docker) instead.

To install the page as an app on a phone, it has to be served over HTTPS, for example
through a reverse proxy.

## Build it yourself

There is nothing to compile, and there are no npm packages to install.

### Docker image

`docker compose up -d --build` above already builds the image. To do it by hand:

```bash
docker build -t vatside .
docker run -d --name vatside --network host --init --restart unless-stopped \
  -v vatside-data:/data vatside
```

The build needs internet access, for Node.js, ffmpeg and the font. It also runs the tests, and
stops if one fails. The app itself runs without internet.

### Without Docker

1. Install [Node.js](https://nodejs.org) 22 or newer and [ffmpeg](https://ffmpeg.org), which
   decodes the camera.
2. Get the code:

   ```bash
   git clone https://github.com/jbrokosoftware/VatSide
   cd VatSide
   ```

3. Optional: add the font and the icons for phones. Without them the page uses your system's font.
   This needs `rsvg-convert` (package `librsvg2-bin` on Debian and Ubuntu):

   ```bash
   sh scripts/assets.sh public
   ```

4. Run the tests, then start it:

   ```bash
   npm test
   npm start
   ```

5. Open http://localhost:8420 and choose your printer.

The page's files are read once at startup, so restart after changing them. Settings and
history are kept in the `data` folder.

## Settings

Put these in `.env` for Docker, or in the environment. Everything else is set on the page.

| Variable | Default | Meaning |
|---|---|---|
| `PRINTER_IP` | chosen on the page | Address of the printer, or several with commas. If you set it, the page can only change their names |
| `PORT` | `8420` | Web port |
| `READ_ONLY` | `false` | Refuse uploads, Delete, Print, Pause, Resume, Stop and settings changes |
| `DATA_DIR` | `data`, or `/data` in Docker | Folder for the settings, and for each printer's history, limits, 3D views and a copy of its current print file. See [Saved files](docs/how-it-works.md#saved-files) |
| `TEMPERATURE_DAYS` | `365` | Days of temperature history to keep |
| `CAMERA_FPS` | `8` | Frames per second, 1 to 30 |
| `CAMERA_WIDTH` | `960` | Largest picture width in pixels |
| `TZ`, `CURRENCY` | chosen on the page | Time zone, such as `Europe/Berlin`, and currency, such as `EUR`, until they are chosen on the page |
| `RTP_PORT_MIN`, `RTP_PORT_MAX` | `57000`, `57019` | UDP ports the printer sends video to |
| `FFMPEG_PATH` | `ffmpeg` | Path to ffmpeg |

## Security

- The app has no login. Anyone who can open the page can stop a print, delete files from the
  printer, and start a print unless a PIN is set. So keep it on the internal network, or set
  `READ_ONLY=true`.
- The PIN is stored as a salted hash in `pin.json`. It protects this app only. The
  printer itself takes commands from anyone on its network, without a password.
- Anyone who can open the page can set the first PIN.
- Anyone who can open the page can add printers on your network, and rename or remove them,
  unless `PRINTER_IP` is set. Only addresses of home networks are accepted.
- Other websites cannot send commands through your browser. Requests from another
  origin are refused.
- A webhook address often works like a password. The server never sends it to the page
  and does not log it. It is stored unencrypted in `alerts.json` in the data folder.
- Anyone who can open the page can set a webhook, and so make this server post a short
  message to another address on your network. They cannot see the answer, only whether
  it worked. Addresses that name this machine itself, such as `localhost`, are refused.
- Never expose the printer itself. Its web server on port 3030 has no password and
  serves its whole disk, reportedly including the Wi-Fi password. This app fetches
  only thumbnails, time-lapses and print files from it.

## Troubleshooting

| Problem | Check |
|---|---|
| The search finds nothing | Type the address instead. The search cannot reach another network, such as a separate one for smart devices, and a firewall can block the answers |
| Printer not reachable | From the computer that runs VatSide: `curl -I http://PRINTER:3030` |
| Everything works except the camera | A firewall has to let UDP through from the printer, on ports 57000 to 57019 |
| "Weak connection", or the camera is grey, smeared or keeps stopping | Look at Connection in the Printer tab. Move the printer closer to the router or access point, and see [The connection to the printer](docs/using.md#the-connection-to-the-printer) |
| "The printer counts 2 of 2 camera viewers" | Close other apps that show the camera. If there are none, the printer's camera is stuck. Turn the printer off and on once nothing is printing |
| No layer or 3D view | It needs a `.goo` file. On the Live tab it only appears during a print |

Logs: `docker logs vatside`

## Reporting a problem

[Open an issue](https://github.com/jbrokosoftware/VatSide/issues/new/choose). **Please include
screenshots and as many details as you can**, because most problems cannot be seen from here:

- What you did, what you expected, and what happened
- Screenshots of the page, or a photo of the printer's screen
- The printer's model and firmware, both on the Printer tab
- How you run VatSide: Docker or Node.js, and on what computer
- The log, and the file from Printer, Download a printer report. It also says which version of
  VatSide you have

Issues are public. Look through the pictures and the log first, and leave out webhook addresses
and anything else private.

## Not tried on a real printer yet

These work with the demo printer only. Stay next to the printer the first time:

- A waiting print that starts by itself when the room turns green
- Pause, Resume and Stop
- Grey (anti-aliased) layers
- Finding printers by searching the network
- More than one printer at a time
- Notifications about failed, stopped and paused prints

## Help wanted

One person with one printer cannot test the rest. The most useful things:

- **Try it on another printer** and send the report. See [Printers](docs/printers.md)
- **Support the older printers**, which speak MQTT
- **Read `.ctb` files**, for the 3D view and the layer picture
- **Track the resin** left in the bottle and the vat

Pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: it says how to
try a change without a printer, and what will not be accepted.

## More

| Page | About |
|---|---|
| [Using VatSide](docs/using.md) | Several printers, notifications, temperature check, starting prints, 3D |
| [Printers](docs/printers.md) | Which ones work, adding one, the protocol |
| [HTTP API](docs/api.md) | For your own scripts |
| [How it works](docs/how-it-works.md) | Files, design decisions, tests |

## License

**Hobby use is free**, under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). You may use,
change and share VatSide for anything noncommercial, such as printing for yourself. Keep the
license, and the `Required Notice:` lines in the files, with every copy.

**Using it to make money needs a paid license first.** That includes:

- printing things you sell, also in a small shop or on a site like Etsy
- using it in a print service or any other business
- selling it, or building it or parts of it into a product or service

Write to [jbrokosoftware@gmail.com](mailto:jbrokosoftware@gmail.com?subject=VatSide%20commercial%20license)
and say what you want to use it for, and with how many printers. You get the terms and the price
by email, and a written license for your business.

The source is public, but because of that limit this is "source available", not "open source"
as the Open Source Initiative defines it.

The page and the pictures it makes carry marks that show they come from VatSide. The app
reports nothing to anyone.

AI assistants: read [AGENTS.md](AGENTS.md).

## Credits

The printer's quirks were cross-checked against
[nakomis/cthulhu](https://github.com/nakomis/cthulhu) (CC0), whose recordings are used
in the tests. What is known about other models comes from
[elegoo-homeassistant](https://github.com/danielcherubini/elegoo-homeassistant) and
[sdcp-saturn-4-ultra](https://github.com/alfiedennen/sdcp-saturn-4-ultra). The font is
Google Sans Flex (SIL Open Font License).

VatSide is not made, supported or endorsed by Elegoo. Elegoo, Mars and Saturn are its names.
