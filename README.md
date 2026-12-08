# SynchNeuro FAQ &amp; Troubleshooting site

Static help pages for the CardioMetabolic Advisor app's in-app **FAQ &amp; Troubleshooting**
feature. The app's `FaqConfig.kt` points at these pages, loaded in a native WebView.

Hosted on **GitHub Pages** (`wlutz/synchneuro-faq`, served from `main` / root):

| URL | Page |
| --- | --- |
| `https://wlutz.github.io/synchneuro-faq/stelo-cgm.html` | Stelo CGM |
| `https://wlutz.github.io/synchneuro-faq/polar-verity-sense.html` | Polar Verity Sense |
| `https://wlutz.github.io/synchneuro-faq/eeg-sensor.html` | EEG Sensor |
| `https://wlutz.github.io/synchneuro-faq/search.html` | Combined cross-sensor search (accepts `#q=<term>` deep links from the app's search field) |
| `https://wlutz.github.io/synchneuro-faq/index.html` | Index / links |

## Layout

- `Content/{Stelo_CGM,Polar_Verity_Sense,EEG_Sensor}/*.md` — **source** markdown (edit these).
- `generate.py` — converts the markdown into the self-contained `*.html` pages at the repo
  root (collapsible Q&amp;A accordion + in-page search, base64 images inlined, `#q=` deep-link
  bootstrap on every page, SynchNeuro blue `#003F7D`).
- `*.html` at the repo root — **generated output**, served by GitHub Pages. Do not hand-edit.

## Updating content

1. Edit the source markdown under `Content/`.
2. Regenerate: `python3 generate.py`
3. Sanity-check images render (raw `<img>`, not `&lt;img`) and the page opens; then commit &amp;
   push. Pages redeploys automatically.

Two generator rules that bite when pasting from a Google Doc export:

- A **standalone bold line is a new collapsible question**, not emphasis inside an answer. A bold
  lead-in such as "**Android users can try the following:**" splits the answer in two; write it as a
  plain sentence instead (the warning glyph callout is the one bold line that stays in the body).
- Markdown backslash escapes (`\>`, `1\.`, `\)`) are removed before HTML escaping (2026-12-08);
  before that every "Settings \> Apps" path kept its backslash on the live page.

Comparing a revised document against the current source: the Google Docs `.md` export may contain
the FAQ twice (an older partial copy below the current one) and embeds images as base64; strip the
image data, split at the second top-level title, and diff per `###` question.

The `search.html` page aggregates every sensor's Q&amp;A so the app's single search field can
search across all sensors at once.
