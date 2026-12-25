# QPCP research volumes: recovered LaTeX sources

The published PDFs are at https://qpcpconjecture.github.io/qpcp-proofs/volumes.html

Status: recovered source; may differ from the published PDF; the PDF is authoritative.

These are LaTeX sources recovered from saved working archives of the sessions
that produced the published research volumes. They were not reconstructed from
the PDFs. Several are checkpoint versions rather than confirmed final editions.
Nothing here states a result: the published PDFs are the record.

## What is here

- `sources/` holds, for each session, only the files its main file reads when
  built (text sources and figures), at their original relative paths.
- `sources/START_HERE_session_report_sources.csv` names the main file per session.
- `BUILD-TABLE.csv` gives, per session, the engine used, the pages built, the
  page count of the published PDF, and any build note.
- `MANIFEST.sha256` lists the SHA-256 of every file under `sources/`.

## Coverage

Sessions 6-11, 13-43 and 47, with partial sources for 44 and 45.
No source was recovered for sessions 1-5, 12, 46, 48, 49 or later.
Sessions 10 and 14 are not in the published series.

## How far the sources were checked

Each main file was built from this package alone. For 28 of the 41 entries the
built page count equals that of the published PDF. Equal page counts do not
show that the text is identical, and no line-by-line comparison was made.
The entries that differ, and the reason where known, are in `BUILD-TABLE.csv`.
Two figure files (sessions 11 and 31) are absent from the recovered archives.

## Changes made to the recovered files

Author lines in title pages and PDF metadata were set to the wording of the
published editions, and one reference to an input file was set to its
published file name. No mathematical text was changed. Working records, logs,
intermediate checkpoints and files no build reads were left out.

## Building

Several main files read files from a parent folder (`../`), so build from the
main file's own folder with the whole session folder present. Most build with
pdfLaTeX; sessions 11, 35, 38, 43 (long report) and 47 need XeLaTeX, and 35
and 47 need the fonts their preambles name.

No licence is stated for these sources.
