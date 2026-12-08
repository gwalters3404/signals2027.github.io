# signals2027.github.io

Backup of the Signal 2027 trends microsite: a library of third-party 2027 trend
reports plus an "Insight lab" that generates cross-topic analysis from them.

The live site is a claude.ai artifact:
https://claude.ai/artifact/XenAkoxughXwVSbZfHmrc4

This repository is a backup of the source and data. It is not what serves the
site, and pushing here does not change the live page.

## What is here

| Path | Contents |
|---|---|
| `site/index.html` | The published page (single file, vanilla JS). |
| `site/fonts/` | Archivo Regular and Bold, used by the PDF export. |
| `site/logo.png` | Logo shown in the header. |
| `data/reports/` | One JSON file per report in the library (200), exported from the site's database. |
| `data/INDEX.md` | Readable index of all reports: publisher, title, date, topics, PDF size. |
| `data/removed/` | Entries for the seven reports removed to free storage, kept so they can be restored. |
| `data/manifests/` | Per-batch source manifests (original filenames, page counts, text length). |
| `scripts/DIGEST_BRIEF.md` | The brief used to summarise each report. |
| `scripts/compress_batch.py` | Compresses a batch of PDFs before upload. |
| `scripts/recompress_hosted.py` | Recompresses large PDFs already hosted, to free storage. |
| `scripts/local_preview_test.js` | Playwright harness that previews the page locally with a mocked runtime. |
| `archive/` | Two earlier designs of the page (first design, and the 8-bit VT323 version). |

## What is not here

The report PDFs. They total about 1 GB, belong to their publishers, and are
hosted as assets on the artifact. Keep the original zip files as the backup for
those.

## Report entry format

Each file in `data/reports/` has:

- `title`, `publisher`, `published`, `url`
- `topics`: one to three of `tech`, `cyber`, `consumer`, `retail`, `marketing`,
  `media`, `food`, `health`, `work`, `finance`, `travel`, `home`, `industry`,
  `sustain`
- `summary`: one or two sentences
- `trends`: five to eight named trends from the report
- `assetId`, `sizeBytes`: the hosted PDF on the artifact
- `createdAt`: sort key derived from the publication date

## Adding more reports

Start a Claude session, give it the site link above and the new PDFs. The
existing page and library can be read from the artifact; this repository is
only needed if the artifact itself is lost.

Storage note: the artifact has a 1 GB cap on hosted files. Large PDFs are
compressed before upload, and some image-heavy ones are stored as
reduced-resolution page images.
