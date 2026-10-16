# One Page Resume

**English** | [中文](README.md)

[![Try it live: edit on the left, live preview on the right](docs/preview.png)](https://one-page-resume.harold811678717.workers.dev/)

A tiny **single-file, install-free, offline-capable** resume builder: type on the left, see a live one-page A4 resume on the right, export to PDF or HTML anytime.

> Live demo: **https://one-page-resume.harold811678717.workers.dev/**
> (You can also download `index.html` and double-click it — it works fully offline.)

---

## Why

Most resume templates either require an account, add a watermark, or break as soon as you edit them in Word. This tool takes a different approach:

- **WYSIWYG** — edit on the left, the resume updates instantly on the right
- **Always one page** — when content grows, the font is auto-scaled to fit a single A4 page (you can also tune font size, line spacing, indents and section gaps yourself)
- **Your data stays with you** — content is stored only in your browser's localStorage; nothing is uploaded
- **Clean export** — no watermark, no footer marks in the exported HTML/PDF

## Features

### Style templates (new)

Switch the resume's **look** in one click — colors, heading bars and borders only. Your content, font size and spacing are untouched:

| Style | Look |
| --- | --- |
| Classic mono | Default: pure black & white, thin rule under headings (safest for printing) |
| Blue headings | Headings and dates in blue, bold blue rule, dark-blue name |
| Bar headings | Light grey heading with a bold blue bar on the left |
| Double rule | Double line under headings, dark grey — formal |
| Soft cards | Each section in a light grey rounded card with a short blue accent line |

The chosen style carries over to **Export PDF / Export HTML**, so the output matches the preview exactly.

### Two-level blocks
- **Sections** (Experience, Projects, Skills, Summary, Education…): rename, reorder, add, delete
- **Blocks** inside a section (a company, a project, an item): also add/remove/reorder
- **Title line**: each block can have its own heading (auto-bold, left title + right date), clearly separated from the body

### Tune the layout
- Body font size (4–20 pt)
- Section gap / block gap
- Line spacing
- Indent step (characters per level)
- Photo size (3:4)

### Writing syntax (Markdown-like)

| Syntax | Result |
| --- | --- |
| blank line | new paragraph |
| `A \|\| B` | left title + right date |
| `A \|\| B \|\| C` | education line (date / school / major) |
| line starting with `Tags:` | tag line |
| `- text` | bullet |
| `1. text` | numbered item (auto indented) |
| leading `Tab` | one level deeper (e.g. sub-items) |
| `**bold**` | bold (or select text and press `Ctrl+B`) |
| `![alt](url)` | image |

### Export
- **Export PDF** — opens the print dialog; choose "Save as PDF" and set margins to "None"
- **Export PNG** — renders the resume into a single image (2× resolution, ~1588×2246) — handy for social posts and chat apps
- **Export HTML** — a single self-contained HTML file (images embedded)
- **Back up / Restore** — JSON backup you can move between machines

### Fullscreen preview (great on phones)
Click the **⛶** button at the top-right of the preview:

- Starts at **60%**; use the slider or **＋ / −** to zoom from **10% to 150%** in **10% steps**
- Once zoomed in you can drag around (pinch-zoom works too); "Fit" jumps back to 100% (exactly fills the width)
- "Export PDF / Export PNG" are available right in the fullscreen toolbar
- Press `Esc` (or click "✕ Close") to exit

## Usage

1. Open https://one-page-resume.harold811678717.workers.dev/
2. The page starts with a **fictional built-in sample** (John Doe / Example Tech Co.). Click "Load sample" to reset it, then replace it with your own content
3. When the preview looks right, click "Export PDF" → "Save as PDF", margins "None"

Offline: download `index.html` and open it in a browser (single file, no dependencies).

**Want to see it in action?** Download a sample JSON and import it with "Restore":

| Sample file | Content |
| --- | --- |
| `example-resume-full.json` | **Full example**: 6 sections / 11 blocks (2 companies, 4 projects, patents, quantified results) — shows how much content still fits on one page |
| `example-resume.json` | Short Chinese sample (张三) |
| `example-resume-en.json` | English sample (John Doe) |

> All people and companies in the samples are fictional — just replace them with your own content.

> Your input is kept only in your own browser's localStorage and never uploaded; exported HTML has images embedded.

### Mobile

On narrow screens (≤720px) the app switches to an **Edit / Preview tab layout** (a switch bar appears at the top; your choice is remembered):

- **Edit tab**: the form takes the full width and the page scrolls normally — no more cramped side-by-side panels
- **Preview tab**: the A4 page fills the width, scaled to fit; **pinch to zoom** for details
- Clicking "Export PDF" from the Edit tab works too — the preview is shown automatically for printing

Desktop layout (>720px) is completely unaffected.

### Language

The UI supports **Chinese and English** (switch at the top-right; the active language is highlighted in green, with a small grey hint underneath such as "Click 中文 to switch to Chinese"). Your choice is remembered, and your resume content is never touched by switching languages.

## Notes

- If the content is very long, the font gets scaled down automatically (the top bar shows the effective size and percentage). For a bigger font, trim some text — one A4 page has a hard limit.
- Inside an **iframe preview**, browsers block printing and downloads. A yellow banner appears in that case: click "Open in new tab". Alternatively, use the "Save it manually" link in the export toast to copy the content out.
- When printing, set **margins to "None"** and keep zoom at 100%, otherwise the browser re-flows the page and it may spill onto a second page.

## Tech

Pure front-end, zero dependencies — all logic lives in one `index.html` (HTML + CSS + vanilla JavaScript):

- One-page auto-fit: compares against "page height − vertical padding − safety margin" and scales the font down until it fits
- Print locks the page to a screen-identical A4 box (`296.5mm`) so what you see is what you get
- Layout parameters are passed via CSS variables (`--sec-gap` / `--block-gap` / `--line-gap` / `--indent-step` / `--photo-w`)
- Data model: `{ settings, header, sections[].blocks[] }`; older saved data is migrated automatically on load
- i18n: a small key/value dictionary for Chinese and English UI text

## License

[MIT](LICENSE) — use it, modify it, commercial use is fine; just keep the copyright notice.

---

## ☕ Buy me a coffee

This tool is free, open-source, works offline and collects no data. If it saved you some time, you can buy me a coffee:

<p align="center">
  <img src="images/tip-alipay-intl.jpg" alt="Alipay+ QR code — buy me a coffee" width="240">
</p>

<p align="center"><b>Scan with Alipay (overseas) · Thank you!</b></p>

> You can also click the "☕ Buy me a coffee" button at the bottom-right of the web app — hovering it shows the same QR code.
> Chinese users: see the [中文说明](README.md#-爱心咖啡--buy-me-a-coffee) for the domestic Alipay QR code.

Thanks for the support 🙏

