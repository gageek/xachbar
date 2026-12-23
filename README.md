# ԽԱՉԲԱՌ (Xachbar) — Daily Armenian Crossword

A New York Times–style daily Armenian crossword puzzle web app built for mobile and desktop browsers.

## Features

- **One puzzle every day + Daily Archive:** 14 distinct, mathematically verified daily puzzles (weekday **5×5 Minis** and weekend **7×7 Editions**) with a live midnight countdown and automatic daily rotation.
- **Verified Armenian vocabulary & aligned bilingual clues:** 117 unique Modern Eastern Armenian words verified against:
  - Eduard Aghayan, *Explanatory Dictionary of Modern Armenian* (Արդի հայերենի բացատրական բառարան)
  - Hrachia Acharian, *Armenian Etymological Dictionary* (Հայերեն արմատական բառարան)
  - Wiktionary Modern Armenian lexical entries & Armenian Swadesh list
  - Encyclopædia Britannica & Wikipedia (geography, composers, literature, cultural landmarks)
- **Armenian-first clues:** Clues display in **ՀԱՅ (Armenian)** by default with identical English equivalents (`ՀԱՅ` → `EN` → `ՀԱՅ+EN`).
- **Standard Armenian Phonetic Keyboard (BARDL / Բառդլ layout):** Ergonomic 4×10 touch keyboard matching standard Armenian Phonetic rows (`Է Թ Փ Ձ Ջ ԵՎ Ր Չ Ճ Ժ` / `Ք Ո Ե Ռ Տ Ը ՈՒ Ի Օ Պ` / `Ա Ս Դ Ֆ Գ Հ Յ Կ Լ Խ` / `Զ Ղ Ց Վ Բ Ն Մ Շ Ծ ⌫`), with dedicated single-square `ՈՒ` and `ԵՎ` keys per Modern Armenian crossword convention (39-letter alphabet). Supports both physical phonetic QWERTY and native Armenian OS keyboards on desktop.
- **Full NYT crossword mechanics:** Across/Down toggle, Pencil mode, Check/Reveal Square/Word/Puzzle, Autocheck, Pause overlay, and responsive full-width mobile grid.
- **Stats, Streaks & Wordle-style sharing:** Persistent local stats (`localStorage`), Gold Star ⭐ clean-solve tracking, solve-time histogram, and one-tap spoiler-free emoji grids (`🟩`, `🟨`, `🟦`, `⬛`).

## Deployment (Zero Build Step)

This project is a self-contained static site (`index.html`).

- **Cloudflare Pages (Recommended):** Connect this repository with build command *(none)* and output directory `/`.
- **GitHub Pages:** Enable Pages in **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.
- **Local preview:** Open `index.html` directly in a browser or run `python3 -m http.server`.
