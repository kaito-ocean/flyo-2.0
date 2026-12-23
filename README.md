# flyo 2.0

A personal website for **flyo**, a CS2 content creator ([Flyo405](https://www.youtube.com/@flyo405) on YouTube).
One HTML file, no build step, no dependencies.

## 👉 [Open the live site](https://kaito-ocean.github.io/flyo-2.0/)

| Page | Link |
| --- | --- |
| Home | https://kaito-ocean.github.io/flyo-2.0/ |
| Videos panel | https://kaito-ocean.github.io/flyo-2.0/#videos |
| Russian version | https://kaito-ocean.github.io/flyo-2.0/#ru |
| Earlier drafts | [1](https://kaito-ocean.github.io/flyo-2.0/drafts/1-first-draft.html) · [2](https://kaito-ocean.github.io/flyo-2.0/drafts/2-dark-noclip.html) · [3](https://kaito-ocean.github.io/flyo-2.0/drafts/3-light-teki-style.html) · [4](https://kaito-ocean.github.io/flyo-2.0/drafts/4-before-videos-panel.html) |

Or scroll through the screenshots below.

---

## Screenshots

### Home (desktop)
![Home page on desktop: headline, About, Channel table, social icons and the sticker-covered crate scene with the cat](screenshots/home-desktop.jpg)

### Videos panel (desktop)
Opens from **Watch videos**. Rows of video cards curve away toward the right edge; the sidebar tracks which section you're in.
![Videos panel on desktop: big "Videos & Edits." title, curved rows of video cards, grey clay cat and section list in the sidebar](screenshots/videos-desktop.jpg)

### Hover cards
Hovering a social icon shows a small profile card with real channel stats.
![Hover card for the Flyo405 YouTube channel showing 13.9K subscribers and 47 videos](screenshots/hover-card-desktop.jpg)

### Phone

| Home | Videos |
| --- | --- |
| <img src="screenshots/home-mobile.jpg" width="300" alt="Home page on a phone"> | <img src="screenshots/videos-mobile.jpg" width="300" alt="Videos panel on a phone, with section tabs at the bottom"> |

---

## Things to try

| Where | What happens |
| --- | --- |
| Move the mouse anywhere | The cat's eyes follow the cursor and the crate scene tilts in 3D |
| Click the cat or the **:3** bubble | Boop (and a meow, if sound is on) |
| **▶ videos** sticker / **Watch videos** button | Opens the videos panel |
| **NOCLIP** tape | The cat drops through the crate |
| **С ДР** star | Birthday confetti |
| **LIVE?** tag / **@flyoff405** tag | Opens Twitch / Telegram |
| 🐾 sticker | Paw cursor |
| Speaker icon | Turns on small UI sounds (off by default) |
| **EN / RU** | Switches the whole page between English and Russian |
| Press <kbd>~</kbd> (or <kbd>ё</kbd>) | Hidden developer console: try `help`, `noclip`, `sv_gravity 0`, `hbd` |

Shortcut links: `index.html#videos` opens straight into the videos panel, `index.html#ru` opens in Russian.

---

## Run it locally

Download the repo (green **Code** button → **Download ZIP**), unzip, and open `index.html` in any browser.

Or from a terminal:

```bash
git clone https://github.com/kaito-ocean/flyo-2.0.git
```

```bash
cd flyo-2.0 && python3 -m http.server 8000
```

Then open http://localhost:8000.

An internet connection is needed for the fonts (Google Fonts) and video thumbnails (loaded from YouTube).

---

## What's in the repo

```
index.html        the site (HTML, CSS and JS in one file)
screenshots/      the images in this README
drafts/           earlier design directions, kept for comparison
```

### Earlier drafts

Click a file name to open that draft live.

| File | Direction |
| --- | --- |
| [`drafts/1-first-draft.html`](https://kaito-ocean.github.io/flyo-2.0/drafts/1-first-draft.html) | Dark radar / HUD look with a kill-feed clip list |
| [`drafts/2-dark-noclip.html`](https://kaito-ocean.github.io/flyo-2.0/drafts/2-dark-noclip.html) | Dark "noclip room" with dev textures, bug-tracker video list and console |
| [`drafts/3-light-teki-style.html`](https://kaito-ocean.github.io/flyo-2.0/drafts/3-light-teki-style.html) | First light version with the crate scene and hover cards |
| [`drafts/4-before-videos-panel.html`](https://kaito-ocean.github.io/flyo-2.0/drafts/4-before-videos-panel.html) | Same, before the videos panel was redesigned |

---

## Design notes

- **Layout inspiration:** the two-column structure, statement headline, About / Stack sections and the "Projects & Work" panel are inspired by [teki.gg](https://www.teki.gg/). All artwork (crates, stickers, the cat) and code are original.
- **Type:** Inter for text, Unbounded for sticker lettering, JetBrains Mono for small labels.
- **Colour:** white and soft greys, with accents from the stickers: pink `#ff2bd6`, orange `#ff7a00`, cyan `#00c2ff`, yellow `#ffd400`.
- **Accessibility:** respects "reduce motion" (all animation switches off), keyboard-focusable icons and cards, Esc closes the panel and console.

## Before it goes live

- [ ] flyo checks the wording in his own voice (About text and card descriptions are drafts)
- [ ] A native speaker checks the Russian text
- [ ] Swap the cat mascot for flyo's own avatar or logo if he has one
- [ ] Add videos from the [flyo](https://www.youtube.com/@flyocs) channel and his biggest videos (links still needed)
- [ ] Update the stats: subscriber and view counts are a snapshot from December 2026
