# Japanese Vocabulary Study Hub

A dependency-free static website for learning **891 Japanese vocabulary words** through 13 reading stories, an endless quiz with spaced repetition, cloze practice, and printable worksheets. No build step, no server, no frameworks — just HTML/CSS/JS. Host it anywhere, including Vercel.

- **Live entry point:** `index.html`
- **Total:** ~48 MB, ~900 files, all asset paths relative
- **Audio:** pre-generated Japanese neural TTS (`ja-JP-NanamiNeural`)

---

## Pages

| Page | What it does |
| :--- | :--- |
| `index.html` | Landing page linking to everything below. |
| `quiz.html` | **Endless quiz.** 4 text directions + 2 audio directions + mixed challenge; spaced repetition; missed-word retry queue; theme & kanji filters; exclusions; favourites; per-theme accuracy; progress chart; export/import; printable word list; dark mode. |
| `stories.html` | **13 original Japanese stories** (~1800 chars each) covering every target word. Furigana, English translation, red-underlined vocabulary, click-word popup, per-story narration, one-story-at-a-time view, dark mode. |
| `cloze.html` | **Fill-in-the-blank** questions taken from the story sentences. |
| `worksheet.html` | **Printable worksheet** of the filtered word list with toggleable columns; **CSV** + **Anki** export. |
| `kanji.html` | **Kanji explorer** — every kanji with all words containing it; search. |
| `grammar.html` | **Grammar notes** — word types, verb conjugation, transitive/intransitive, keigo, particles, counters, conjunctions. |
| `StoriesClaudeV1.html`, `StoriesClaudePolite.html` | Alternative versions of the story collection. |
| `story.html` | The original single short story ("中止になった日" / *The Day It Was Cancelled*). |
| `vocab.md`, `stories.md`, `story.md` | Plain-text Markdown versions. |

---

## Quiz features (`quiz.html`)

**Question modes**
- Word → Meaning · Meaning → Word · Reading → Word · Word → Reading · **Audio → Word** · **Audio → Meaning** · **Mixed challenge**
- Clicking **any answer option** plays the question word's example audio; you can replay on every click.

**Correcting**
- A wrong pick **removes that option** and lets you retry; it doesn't end the question. Scoring still counts a first-try-wrong once.
- The question word's example audio plays on every option click.

**Word selection**
- **Spaced repetition** (per-word ease/interval; due words prioritised; "smart review" toggle)
- **Missed-word retry** after a few questions
- **Theme filter** (counts of remaining words per theme) + **"favourites only"** + **★ Favourites**
- **Kanji filter** (words containing a chosen kanji)
- **Exclusions** — "Do not ask this word again"; restore from the excluded table

**Tracking**
- Correct / answered / streak / best streak / accuracy
- Due-for-review · mastered
- **Accuracy by theme**
- **Progress chart** (canvas, recent history)
- **Favourites** (separate review collection)

**Audio speed** — 0.75× / 1× / 1.25× / 1.5×.

**Controls**
- **Export / Import** progress (JSON: exclusions, favourites, SRS, stats, settings, history)
- **Anki export** · **CSV export** of the (filtered) word list; **import your own CSV/TSV vocabulary** (word, reading, meaning, theme)
- **Dark mode**
- **Top-right tools:** Next question · exclude · star

**Word list ("Show word list")**
- Full table: Word · Reading · Meaning · Theme · Example (JP+EN) · 🔊 Audio
- **Search**, **theme filter**, **kanji filter**, sort (word/reading/meaning/theme/**kanji**, asc/desc), live counts
- **Print list** (clean print: no audio/checkbox columns, words not wrapped, scroll removed)
- Works together with the same filters saved for `worksheet.html`
- **Excluded words** rendered as the same full table, with restore

**Accessibility/UX**
- Large text; keyboard shortcuts (1–4 answer, etc.); printable pages; persistent localStorage where available

---

## Story features (`stories.html`)

- **Furigana** generated with **fugashi + UniDic**, kanji/kana-aligned, clean `<ruby>X<rt>reading</rt></ruby>`, no `<rt>` inside spans
- **Red-underlined target vocabulary** (all occurrences), **English translation** beside each paragraph
- **Click a word** → popup with word, reading, meaning, theme, story number
- **Per-story Japanese narration** (`story1.mp3`…`story13.mp3`), embedded player
- **Single-story view** with clickable title list at top; scroll position preserved
- **Full-screen width**, **dark mode**, **Quiz** and **Cloze** links
- Word list per story

---

## Offline / installable (PWA)

- `manifest.json` + `sw.js` service worker + `icon.svg`; every page registers it.
- Caches pages + audio; **works offline** after first visit; installable ("Add to Home Screen"). Requires `http://`/`https://` (not `file://`); on Vercel it just works.

## Site-wide

- All paths **relative**; works from `file://`, `localhost`, or any host
- **Dark mode** on quiz, cloze, worksheet and story pages
- Print styles
- No analytics, no tracking, no external requests at runtime (audio is local)

---

## Project structure

```
.
├── index.html                 Landing page
├── quiz.html                  Endless vocabulary quiz
├── stories.html               13-story reader (furigana, English, audio, popups)
├── cloze.html                 Fill-in-the-blank from stories
├── worksheet.html             Printable filtered word list + CSV/Anki export
├── kanji.html                 Kanji explorer
├── grammar.html               Grammar notes
├── StoriesClaudeV1.html       Alternative story set
├── StoriesClaudePolite.html   Polite/keigo story variant
├── story.html                 Original short story
├── quiz_audio/                ex0001.mp3 … ex0891.mp3 (example-sentence TTS)
├── story.mp3, story1..13.mp3  Story + example narration
├── vocab.md                   All 891 words (Markdown)
├── stories.md                 All 13 stories + word lists (Markdown)
├── story.md                   Original short story (Markdown)
├── vercel.json                Vercel: cleanUrls + audio caching
├── manifest.json              PWA manifest
├── sw.js                      Offline service worker
├── icon.svg                   App icon
├── DEPLOY.md                  Deployment instructions
└── README.md                  This file
```

### Vocabulary sources
- `vocab.md` — canonical 891-word list (word, reading, meaning, theme), extracted from source material

---

## Run locally

No installation. Either:
- Open `index.html` directly in a browser, or
- Serve the folder (recommended so `localStorage` + audio always work):

```
# any static server, e.g.
npx serve .
# or
python -m http.server 8000
```

Then visit `http://localhost:8000`.

**Note:** `localStorage` (progress, exclusions, favourites, dark mode) is reliable over `http://`/`https://`; some browsers restrict it on `file://`. Use a local server if persistence doesn't stick.

---

## Deploy to Vercel

No build needed. See **[DEPLOY.md](DEPLOY.md)**. Short version:

**Drag & drop:** vercel.com → Add New → Project → drag this folder → Deploy. (`index.html` at root, `vercel.json` applied automatically.)

**CLI:**
```
vercel login
vercel deploy --prod
```

**Git:** `git init` + push to GitHub → Vercel "Import Git Repository".

---

## Audio generation

- Narration + example-sentence audio produced with **edge-tts** using **`ja-JP-NanamiNeural`** at ~0.95× pace; committed as `.mp3`.
- Story audio one file per story; quiz examples one file per word.

## Furigana generation

- Reading + ruby markup generated with **fugashi + unidic-lite** (full-sentence context); clean kanji/kana alignment; popups re-applied to target words.

---

## Rebuilding (optional)

The static output is committed; no rebuild is required to run. The Python generator scripts live in a separate build workspace (`make_quiz_v2.py`, `make_cloze.py`, `make_worksheet.py`, `build_stories.py`, `fix_furigana2.py`, `furigana2.py`, `make_ex_audio.py`, `dark_stories.py`, `rework_layout.py`, `add_popups.py`, …) and need Python 3 plus `pip install pykakasi edge-tts fugashi unidic-lite` to regenerate assets.

---

## Credits

- Vocabulary content extracted from provided source lists.
- Japanese voice: **edge-tts `ja-JP-NanamiNeural`**.
- Furigana: **fugashi** + **UniDic**.

## License

Static front-end code is yours to use. The bundled vocabulary reflects the source materials it was built from.
