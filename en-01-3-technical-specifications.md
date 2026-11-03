# Technical specifications

## Stack

- Python 3 with GTK 4 (≥ 4.10) and PyGObject; `keyring` for the token (`python3-keyring`)
- Network through the standard library's `urllib`; no other Python dependencies
- Data in SQLite (`sqlite3`); i18n with `gettext`; GPL-3.0-or-later licence
- Application ID: `io.github.seguidodoblado.Grepleo`

## Job sources (Apify)

Each source is a module in `sources/` that translates its input and output to the program's own. They run through
Apify's *run-sync-get-dataset-items* API with `maxTotalChargeUsd` as a URL parameter.

| Source | Actor | Description | Cost (free plan) |
|---|---|---|---|
| InfoJobs | `igolaizola/infojobs-scraper` | Summary card only | $0.001 + $0.001 per offer |
| Indeed | `valig/indeed-jobs-scraper` | Full description | $0.001 + $0.0001 per offer |
| LinkedIn | `valig/linkedin-jobs-scraper` | Full description | $0.001 + $0.0004 per offer |

All three are **community Actors**: they may change or disappear. Prices are those of Apify's free plan at the
time of writing. Each source fails independently, and Apify errors (401, 402, 403, 404, 408, 429…) are shown with a
clear message.

## Evaluation (`matching.py`)

Each criterion gives **met** (✓), **not met** (✗) or **unknown** (?). The criteria are: each must-have and
nice-to-have requirement, what you prefer to avoid, experience, salary, work mode, location, studies and languages.

- Requirements are matched as whole words, ignoring case and accents; synonyms are separated with `|`.
- Experience is read from texts such as "3 years", "2 to 4 years", "minimum 5" or "no experience".
- Salaries are normalised to gross annual euros.
- A **summary card** never counts against you: what can't be checked is "?".
- Weights: must-have 3, nice-to-have 1, avoid 2, experience/salary/work mode/location/languages 2, studies 1.
- **Fit**: *High* if the score is ≥ 0.75 and no must-have is missing; *Medium* if ≥ 0.45; *Low* otherwise; *No data*
  if nothing could be checked.

## Local data

- Settings: `~/.config/grepleo/settings.json` (language, theme and maximum spend; default $1).
- Database: `~/.local/share/grepleo/grepleo.db` (profiles, searches, offers and results).
- The Apify token goes to the **system keyring** (service `grepleo`), never to a file.

## Spending control

Before searching, the cost is estimated from the number of offers per source; above $0.25 confirmation is
requested. The per-search cap (Preferences, $0.1 to $50) is split across the chosen sources and, when an estimate
would exceed it, **reduces the number of offers requested** from that source (5 to 500 per source, 50 by default).

## Export

The HTML report is a single self-contained file, with escaped text, only `http(s)` links and a small filter. In
the CSV, cells that would start with `=`, `+`, `-` or `@` are neutralised against formula injection.

See also: [File structure](en-01-6-file-structure).
