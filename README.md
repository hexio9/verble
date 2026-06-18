# Verble

A Wordle-style word game that lets you play any of the last 30 daily puzzles, with stats saved in your browser. It's a single self-contained HTML file — no build step, no dependencies, no backend.

## Features

- **Play past puzzles** — pick any of the 30 most recent daily puzzles (May 19 – June 17, 2026, puzzles #1795–#1824) from a date list.
- **Real rules** — six guesses, green/yellow/gray feedback with correct duplicate-letter handling, and guesses validated against the full 14,855-word allowed list (invalid words are rejected).
- **On-screen and physical keyboard** — type with your keyboard or tap the on-screen one; keys color by best result.
- **Saved stats** — games played, win %, current and max streak, and a guess-distribution bar chart, kept in your browser.
- **Replay finished puzzles** — solved dates are marked, and tapping one shows the board exactly as you played it.
- **Share** — copy your result as the classic emoji grid.

## How to play

1. Open the page and pick a date.
2. Guess a five-letter word and press Enter.
3. Tiles flip to show feedback: green = right letter, right spot; yellow = right letter, wrong spot; gray = not in the word.
4. Solve it in six tries. Your stats update automatically.

## Hosting on GitHub Pages

1. Create a public repository.
2. Add `index.html` to it.
3. Go to **Settings → Pages**, set the source to deploy from your `main` branch (root folder), and save.
4. After a minute or two the site is live at `https://yourusername.github.io/repo-name/`.

That's the whole setup. Pushing a change to `index.html` updates the live site automatically.

## How it works

Everything is baked into `index.html`: the styling, the game logic, the puzzle answers, and the word list used for validating guesses. Nothing is fetched from the network. Stats are stored locally in your browser via local storage.

## Notes

- **Stats are per-browser.** Progress is saved on the device and browser you play in; it does not sync across devices, and clearing your browser data resets it.
- **Answers are in the page source.** Since the puzzles ship inside the file, anyone can view the source and read them. This is meant as a fun replay tool, not a secret daily challenge.
- **Clipboard.** Copying results works on the live HTTPS site; some sandboxed previews may block it.

## Disclaimer

Verble is an independent personal project and is not affiliated with, endorsed by, or connected to The New York Times or Wordle.
