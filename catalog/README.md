# The catalogue as tables

Plain CSV and JSON, readable without any software.

* **Codes.** Every recording has one code, spelled exactly as the Krishnamurti Foundation Trust prints it in
  its Full-Length Directory (2026): place + year (or season) + event type + number, e.g. `SA80T3` (Saanen 1980,
  Public Talk 3), `MA8182Q1` (Madras 1981-82, Question & Answer Meeting 1), `BRGS75CB7` (Brockwood Park & Gstaad
  1975, conversation with David Bohm 7). Extracts add a suffix: `OJ79T6-EX01`. Zero padding is not significant
  (`GSBR74DT1` = `GSBR74DT01`).
* **Provisional codes.** Recordings KFT has not catalogued yet, and every transcribed event without a published
  recording, have a provisional code built the same way from KFT's own description, e.g. "Public Talk 1, London,
  5 March 1967" -> `LO67T1`. Where a place has two series of the same kind in one year they are numbered
  series.number, as KFT does (`BR78DSS1.1`-`1.5`, `BR78DSS2.1`-`2.4`). Places KFT has no code for (almost all
  before 1961) have two-letter codes of their own. Santa Cruz is `SZ`, as KFT's `SC` is Schönried.

| File | What it holds |
| --- | --- |
| `recordings.csv` | Every published full-length recording: code, whether the code is KFT's or provisional, video or audio, date and where the date comes from, place, title, collection, series, YouTube id or source, captions, KFT transcript and how it was matched |
| `events.csv` | Every known public event 1933–1986 (one per KFT transcript, plus recordings without one), its code and status: published recording, transcript only (1961–1986, when most talks were recorded) or transcript only (before regular recording) |
| `event_codes.csv` | The code of every KFT transcript and whether it is KFT's or provisional |
| `crosswalk.csv` | Recording code <-> KFT transcript, with how sure the match is (`exact`, `probable`, `date differs`) |
| `kft_transcripts.json` | The titles and links of KFT's transcripts, from kfoundation.org |
| `kft_directory_codes.csv` | Every code in KFT's full-length directories 2021–2027 and the editions it appears in |
| `code_aliases.csv` | Every other spelling of a code met in any source, with the code it stands for |
| `provisional_codes.csv` | Recordings published since the 2026 directory, with their provisional codes |
| `kft_unreleased_extracts.csv` | Extracts KFT marks as "from a full recording not yet on YouTube" |
| `known_unreleased.csv` | Recordings KFT's own directories show to exist but has not published, with the evidence |
| `kft_errata.csv` | Inconsistencies found in KFT's directories and podcasts |
| `leads.csv` | Sources still to identify or compare |
| `channel_skip.csv` | Channel uploads that are clips, not full-length recordings |
