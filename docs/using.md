# Using VatSide

## Several printers

![The search lists the printers on the network, and marks the ones already added](images/add-printer.png)

The name under "VatSide" is the printer you are looking at. Press **+** beside it to add another:
VatSide searches the network, or you type the address. With two or more, each printer gets a
tab. The others show their progress there, or "Paused", "Problem" or "Offline".

| Each printer has its own | All printers share |
|---|---|
| Camera, files, past prints and waiting print | Webhook, and which messages are sent |
| Temperature history, limits and sensor correction | PIN |
| Name | Time zone and currency |

Everything you do is for the printer whose tab is open. With several, the dialogs for Print,
Pause, Stop and Limits name it, and so do the notifications.

Under Setup in the Printer tab:

- **Change its name.** Without a name of your own, it has the one the printer reports. A second
  printer of the same model gets a number.
- **Change its address**, if the router gave it a new one. Its history and limits stay.
- **Remove this printer.** This deletes its temperature history and limits from VatSide. Nothing
  changes on the printer, and a print keeps running. It is refused while a print waits to
  start or a file is being uploaded.

Each device remembers the printer it showed last. A bookmark of a tab opens that printer.

To set the printers on the server, list their addresses in `PRINTER_IP`, separated by commas.
The page can then only change their names. The first address is always the first printer, and
so on, so put a new one at the end.

## Notifications

The app can post to a webhook. Open Printer, Notifications, Set up, paste the
address, choose Send a test, then Save. Each kind of message can be switched off:

| Option | Sent when | `event` |
|---|---|---|
| A print finishes | The printer records the print as completed | `finished` |
| A print fails | The printer gives a reason, such as a warped or missing model (from its camera) or low resin. Also when it shows an error | `failed`, `problem` |
| A print stops unexpectedly | It ended early with no reason, for example at the printer's screen or in a power cut | `stopped` |
| A print pauses unexpectedly | It was not paused from this app | `paused` |
| The temperature turns green | The room comes into the green range, by the printer's own sensor. See [Temperature check](#temperature-check) | `ready` |
| A waiting print starts, or cannot | A print that waited for the temperature starts, fails to start or is cancelled. See [Starting a print](#starting-a-print) | `queued` |
| The printer goes offline | It has been unreachable for 10 minutes, or the time you set, and again when it is back | `offline`, `online` |

The address decides what is sent, as JSON in a `POST`:

| Service | Body |
|---|---|
| Discord | `content`. It pings the user whose ID you enter, and nobody else |
| Slack, Google Chat | `text` |
| Anything else, such as Home Assistant, n8n or your own script | `text` and `message` (the same words), `event` (see above, or `test`) and `printer` (its name) |

With several printers, each message starts with the printer's name.

A service that insists on another format needs something in between, such as Home
Assistant or n8n. To get a Discord address, open the channel's settings, then
Integrations, Webhooks, New Webhook, Copy Webhook URL. To get your user ID, turn on
Developer Mode in Discord's settings under Advanced, then right-click or hold your name
and choose Copy User ID.

- Turning the printer off counts as offline, because the app cannot tell the
  difference. It sends one message, not one every few minutes.
- How a print ended comes from the printer's own record, so a print that ends while the
  app is off or the printer is unreachable is still reported afterwards.
- Whether the camera notices a failure is up to the printer. The app only passes on
  what it reports. No such report has been seen on the real printer yet.
- The green message needs the printer on, and waits up to two hours after a print, while
  the sensor is warm. It is sent again only after the room has been more than 1 °C
  outside the green range.
- Restarting or updating the app does not repeat a message.
- If the webhook cannot be reached, the app tries again every 5 minutes for a day.
- If this server is off or has no network, no message can be sent.
- Times in messages follow the time zone in the Printer tab. The first device that opens the
  page sets it, and you can change it there.

## The connection to the printer

![The Printer tab, with the connection and how often it was lost](images/connection.png)

Printers say that they are on Wi-Fi, but not how strong the signal is. So VatSide shows what it
notices itself, under "About this printer" in the Printer tab:

| Connection | Meaning |
|---|---|
| Good | The printer answers fast, and was not lost in the last hour |
| Unsteady | It was lost once or twice in the last hour, missed an answer in the last 5 minutes, takes a second or longer, or a little of the video gets lost |
| Weak | It was lost three times or more in the last hour, misses at least one in five answers, or so much of the video gets lost that the picture is grey or smeared. The top of the page says "Weak connection" too |

- "Connection lost" counts the last 24 hours. It starts again when VatSide does, and then
  says since when.
- Open the camera for a minute for the best reading. Lost video is the clearest sign, because
  everything else is sent again until it arrives. The printers never send lost video again.
- Turning the printer off counts as lost too, because the app cannot tell the difference.
- A slow answer can also mean that the printer is busy. For the real signal, look for the
  printer in the app of your router.
- A print goes on without a connection, because the file is on the printer. The camera is the
  first thing to stop.

## Temperature check

| Colour | Meaning | Default |
|---|---|---|
| Green | Good to print | 25 to 30 °C (77 to 86 °F) |
| Yellow | Be careful | 20 to 25 °C, or 30 to 35 °C |
| Red | Do not print | Below 20 °C (68 °F) or above 35 °C (95 °F) |

The defaults follow Elegoo's advice: resin at 25 to 30 °C, a room of 25 to 35 °C,
and possible failures below 20 °C. Limits are saved on the server, so every device
uses the same ones.

The printer's only thermometer is on its LED, so the check is an estimate:

- While printing, the LED (the printer's UV light) heats the sensor. The page then
  shows the UV light's temperature and hides the check. If even the warm sensor reads
  below green, the room is certainly too cold, and the check stays.
- For two hours after a print the sensor may still be warm. The check waits,
  unless the reading is already too cold.
- A printer that has been on for hours can read a few degrees above the room. To
  correct this, compare it with a room thermometer and enter the difference as the
  sensor correction under Limits.

## Starting a print

![The dialog that starts a print](images/start-print.png)

The Prints tab lists the `.goo` files on the printer. Upload adds one. It has to be
sliced for your printer already, because the printer cannot slice a model. An upload
never starts a print, and it is refused while the printer is busy or when the name is
taken. The printer checks a new file before it can be printed, which takes a while for a large
one. The page says so and waits.

Each file says whether you printed it before. A green check means that it was printed to the end,
with the day of the last time. A blue ring means that it is still to be printed: it never was, or its
prints failed or were stopped. This comes from the past prints that the printer keeps, so it also
counts prints started without VatSide. A new file with the name of an old one counts as not
printed, unless it has exactly as many layers.

The cube beside a file shows it [in 3D](#prints-in-3d), with its supports, before you print it.

The bin beside a file deletes it from the printer, after asking you to confirm. This cannot be
undone. During a print you can delete any file except the one being printed. A file that is
waiting to be printed stays too.

Print opens a dialog with the slicer's time and resin, the live camera, and a box to tick
when the printer is ready: plate on, empty and clean, enough clean resin, cover closed.
Then choose one:

- **Now**, at any temperature. The dialog says when the room is too cold.
- **When the temperature is green.** If it is green already, the print starts right away. If
  not, it waits on the Live tab, where it can be cancelled, and starts as soon as the room
  turns green.

A waiting print:

- never starts on a warm sensor. After a print it waits until the reading is about the
  room again, up to 2 hours
- waits while the printer is off, unreachable, or reports a problem
- is cancelled when anything else is printed, because the plate may not be empty any
  more, and after 24 hours
- survives a restart of this app
- is tried once. If it does not start, the Live tab says why
- sends a notification when it starts, is cancelled or fails, if a webhook is set

**The app cannot tell by itself that the plate is empty.** The camera looks across the
vat. A tall print hanging from the plate is easy to see, but a small one can be above the
picture, and so can the plate. That is why a person looks at the picture and ticks the
box.

The temperature is that of the air at the printer. Resin that stood in the cold needs
longer to warm up.

### PIN

The Printer tab can set a PIN of 4 to 8 digits. It is then needed to start a print or to
let one wait, on every printer. Uploading, deleting a file, Pause, Resume, Stop and cancelling
a waiting print need no PIN. Five wrong tries lock it for a minute.

Forgot it? Delete the file and restart the app:

```bash
docker exec vatside rm /data/pin.json && docker restart vatside
```

## Prints in 3D

![A file from the list in 3D, with three chess rooks on the build plate](images/file-3d.png)

The cube beside a file on the Prints tab shows it in 3D: every part on the build plate, with
its supports. This works at any time, also during a print.

During a print, the Live tab can switch between Camera, Layer and 3D. There the part
already printed is solid, the current layer is pink, and what is still to come is a
faint ghost.

It stands the way it does in the slicer. In the printer it hangs upside down.

- Drag to turn it. With two fingers, pinch to zoom and drag to move it. Double-click to start
  over.
- With a mouse, scroll to zoom, and drag with the right button or with Shift to move it. On the
  Live tab, hold Ctrl to zoom, because scrolling moves the page. The arrow, plus and minus keys
  work too.
- A file that was uploaded in VatSide opens at once. Any other file has to be read from the
  printer the first time, which takes about half a minute for 100 MB, and longer over weak
  Wi-Fi. You can close it meanwhile. After that it opens at once too.
- It shows what the file says, not what the camera sees. A failed print looks fine here.
- Details smaller than about half a millimetre are lost.
