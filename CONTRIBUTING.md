# Contributing

Thank you for helping. The most useful thing is trying VatSide on a printer other than the
Mars 5 Ultra: see [Printers](docs/printers.md). No code needed.

## Reporting a problem

Open an issue with what you did, what you expected and what happened. Add the printer model
and firmware, and the report from Printer, Download a printer report.

Do not post webhook addresses, your printer's address or pictures you want to keep private.

## Pull requests

### Before you start

- **A small fix:** just send it.
- **Anything bigger:** open an issue first, so nobody works for nothing.
- One change per pull request. Two small ones are easier to check than one big one.

### Steps

1. Fork the repository and make a branch from `main`.
2. Make the change. Try it with `npm run demo`, which needs no printer. It has two printers.
   `DEMO_PRINTER` picks other models, `DEMO_STATE=idle` shows the page between prints, and
   `DEMO_STATE=new` the search for a printer.
3. Run `npm test`. Add a test for what you changed.
4. **Keep the README and `docs/` up to date, in the same pull request.** Describe what is new,
   correct what is no longer true, and replace the pictures in `docs/images` that no longer
   look like the app. Pictures show the demo printers only.
5. Open the pull request, and say **what you tried it on**: the demo, or which real printer and
   firmware. "Only the demo" is a fine answer.
6. If the page looks different, show it in the pull request, on a phone and a PC.

Commit messages start with what they are: `fix:`, `feat:`, `docs:` or `test:`.

### Rules

- **Safety first.** Nothing starts, stops or changes a print unless a person asked for it, and
  a print never starts without someone confirming that the plate is empty. A change to
  starting, pausing, stopping or uploading needs a test.
- **No npm packages** in the app, and no build step for the page.
- **No tracking, no cloud, no accounts.** The app sends nothing to anyone, except to a webhook
  the user has set.
- **Every code file starts with the `Required Notice:` lines.** Copy them into new files, and
  leave them in the others. `npm test` checks this.
- Text on the page is short and plain. Colour never carries a meaning alone.
- If an AI tool wrote some of it, read it, understand it and test it yourself before you send it.

### What happens next

GitHub runs the tests and builds the image for every pull request. On your first ones, that starts
after the owner allows it. Renovate opens the pull requests for new versions of Node.js.

One person looks after this project in their spare time, so an answer can take a while. Every
change needs the owner's approval before it goes into `main`, and new commits after an approval
need a new one. You may be asked for changes. A pull request can also be declined, for example because it is hard to
test without the printer, or makes the app harder to look after. That is not about you.

## License of contributions

VatSide is under the [PolyForm Noncommercial License](LICENSE.md), and its owner may offer it
to companies under other terms. By sending a change you confirm that you wrote it or may
share it, and you let the project's owner use and license it under those and any other terms.
You keep the copyright on your work.
