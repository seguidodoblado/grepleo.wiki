# Technical specifications

## Stack

- Python 3 with GTK 4 (≥ 4.10) and PyGObject; `keyring` for the token (`python3-keyring`)
- Network through the standard library's `urllib`; no other Python dependencies
- Data in SQLite (`sqlite3`); i18n with `gettext`; PolyForm Noncommercial 1.0.0 licence
- Application ID: `io.github.seguidodoblado.Grepleo`

## Job sources (Apify)

Each source is a module in `sources/` that translates its input and output to the program's own. They run through
Apify's *run-sync-get-dataset-items* API with `maxTotalChargeUsd` as a URL parameter.

| Source | Actor | Description | Cost (free plan) |
|---|---|---|---|
| InfoJobs | `unfenced-group/infojobs-net-scraper` | Full description (`fetchDetails`), itemised salary and work mode | $0.00005 + $0.00079 per offer |
| Indeed | `valig/indeed-jobs-scraper` | Full description | $0.001 + $0.0001 per offer |
| LinkedIn | `valig/linkedin-jobs-scraper` | Full description | $0.001 + $0.0004 per offer |
| Tecnoempleo | `blackfalcondata/tecnoempleo-scraper` | Full description, itemised salary and technologies | $0.01 + $0.0015 per offer |
| Michael Page | *(no Actor: direct read of `michaelpage.es`)* | Full description and sector; salary only as a minimum band | Free |

InfoJobs has no “remote only” filter in its Actor: it is applied locally to what it returns (`Source.refine`). The first four are **community Actors**: they may change or disappear. Prices are those of Apify's free plan at the
time of writing. Each source fails independently, and Apify errors (401, 402, 403, 404, 408, 429…) are shown with a
clear message.

**Michael Page is a local source** (`sources/michaelpage.py`): it reads its public website from your computer with `urllib`,
without Apify, a token or any cost. It requests the result pages (`/jobs?search=…&page=N`, 30 offers per page, up to 4
pages) and each offer's page (JSON-LD `JobPosting`, 3 requests at a time with a 0.4 s pause), only on routes its
`robots.txt` allows, and identifies itself as `Grepleo/<version>`. The site requires all words at once and answers 404 when there are no offers: a 404 is treated as “no results” and a comma-separated list is searched term by term. The site does not filter by free-text city, so the
location is filtered locally (keeping remote offers). The salary is the portal's minimum band (40, 60, 80 thousand…): it is
shown as “from X €” and does not score the salary criterion. If the list fails, the error is shown; if an offer's page
fails, the summary is kept and marked as a summary card.

> All the weights, credits and thresholds, with their origin and where to change them, are in [Weights & Thresholds](en-01-10-weights-and-thresholds).

## Evaluation (`matching.py`)

Each criterion gives **met** (✓), **partial** (◐), **not met** (✗) or **unknown** (?). The criteria are what the offer
**asks for**: each technology of the requirements catalogue (plus what is in your profile and radars) that it mentions, the soft
skills it mentions, what you prefer to avoid, experience, role level, salary, work mode, location, studies and languages.
What you have and the offer does not mention does not count.

- Requirements are matched as whole words, ignoring case and accents; synonyms are separated with `|`.
- Experience is read from texts such as "3 years", "2 to 4 years", "minimum 5" or "no experience".
- Salaries are normalised to gross annual euros.
- A **summary card** never counts against you: what can't be checked is "?".
- What you have (`_my_skills`): your radar axes and your list skills, each with its **own level** from 0 to 10 (`Profile.skill_levels`; with no level, what you mastered counts 10 and what you knew 7), the radar's coming first if it is in one. The credit of an asked skill is `min(level, asked) / asked` (≥ 0.8 counts as covered); if you do not have it but have something similar (`similar.py`, tool groups), 0.6 of the credit of the similar one; a generic term (“Cloud”, “IaC”, “CI/CD”) is covered by any of its specific ones, “CI” plus “CD” cover “CI/CD”, and having the platform or the base covers 0.9 of what is asked of it (AWS for EC2, S3 or EKS; Git for GitHub; SQL for PostgreSQL).
- Weights: skill asked as a requirement (or in the title) 3, as nice-to-have 2, only mentioned 1; soft 1; avoid 2; experience 3 (if 1 or 2 years are missing it covers 0.6 or 0.3); role level 3; salary/work mode/location/languages 2; studies 1.
- **Fit**: the score is the sum of weight × credit over the sum of weights; *High* ≥ 0.80, *Medium* ≥ 0.55, *Low* otherwise, *No data* if nothing could be checked. A gap subtracts but does not fix the fit. If what is asked in skills weighs less than 6, the difference counts as not covered, so an offer that specifies nothing cannot be High on its conditions alone.

## Skills radars (`radar.py`, `ui/radar_view.py`, `ui/radar_panel.py`, `ui/skills_window.py`)

Each radar compares two polygons on the same 0-to-10 scale: **your level** and **what the offer asks**. A radar's **overlap** is the sum of `min(your level, what it asks)` divided by the sum of what it asks, counting only the axes the offer asks for and that can be known; the **overall overlap** does the same with all radars together.

- **General radar** (`general_radar`): five axes. From the offer: how many technologies it cites (`asked_specs`, each once, capped at 10), two for each soft skill it cites, the years it asks, the highest language level and the studies. Your side: in **technical and soft**, what you cover of what it cites (`coverage_shares`, with the fit's partial credit) at the same height as what it asks (cites 15 and you cover 60 % marks the same as cites 10 and you cover 60 %); experience = your years; languages = your best CEFR level; studies = vocational 3.3, degree 6.7 and master 10. There are no general radar sliders any more.
- **Radars by topic** (`Profile.radars`, `topic_radar`): defined by the profile, 3 to 8 elements each. Each element is a term with synonyms and your level (`AWS|amazon web services = 8`). What the offer asks of an element (`term_demand`) comes from its text structured into sections: **10** if it cites it as a requirement or in the title, **7** if it cites it as nice-to-have (under “Se valorará”, “Deseables”, “Nice to have”… or with a mark like “deseable” or “plus” on the same line), **5** if it only mentions it, **0** if it does not appear and **“?”** if the card is a summary and does not cite it.
- **Propose** (`suggest_radars`): groups the profile's technical skills into Cloud, Languages, Data, Methodologies and tools, and Systems and networks (topics with fewer than three elements are gathered under “Other skills”), and the soft ones apart; must-haves start at 7 and nice-to-haves at 5.
- They are drawn with Cairo (`python3-gi-cairo`): rings and axes, your polygon with a radial gradient that intensifies towards the edges and the offer's on top, dashed and in its fit colour. A 0 or “?” value is drawn with a minimum radius (`drawn_value`) so the radar is always a complete polygon and does not collapse into a line; the real value stays in the tooltip and in the overlap, and an axis without data carries a hollow circle and “?” in its label.

## Market (`market.py`, `ui/market_page.py`)

The profile's radars against the **average** demand of the offers you see (all of them, only the high or medium fit ones, or only the low fit ones). An axis' demand is the average among the offers that ask for it and its weight in the overlap is the share of offers that ask for it (`RadarData.weights`); in technical and soft, your side is what you cover of what each offer cites. It is computed in a thread when the tab is opened, with a token to discard old results and a key that avoids recomputing if nothing changed. Details in [Weights & Thresholds](en-01-10-weights-and-thresholds).

## Study plan (`study.py`, `ui/study_links.py`)

`study_plan(market)` ranks the topic radars' axes where the average demand exceeds your level by `share of offers that ask for it × (demand − level)`. `certifications_for(name)` looks up in an own table (`CERTIFICATIONS`, with `LAST_REVIEW`) the topic's certifications or, if it is a platform's service, the platform's (`similar.parents_of`); `course_links(name)` builds the Udemy (`lang=es|en`) and Coursera (`language=Spanish|English`) searches. The application does not query those sites: the “Study” button only opens the addresses in the browser.

## Map (`geocode.py`, `ui/map_page.py`)

The visible offers as libshumate markers (`gir1.2-shumate-1.0`, optional with a notice) over OpenStreetMap images (no key); in the dark theme the map is inverted with a CSS filter and each marker is inverted again to keep its colour. Each marker is a place, in the colour of the best fit among its offers. `clean_place()` drops what is remote or has no place and cleans the text; `Geocoder` asks **Nominatim** (one request per second, `Grepleo/x.y.z` agent) in a thread, and the results —including “not found” ones— are stored in the `geocache` table; a network failure stops the batch and is not stored.

## Estimated ATS compatibility (`ats.py`)

An ATS (*applicant tracking system*) is the program many companies use to screen CVs before a person reads them. **There is no published success percentage**: each company configures its own. Grepleo computes locally an **explainable estimate** from what those filters usually look at:

| Part | Weight | How it is measured |
|---|---|---|
| Keywords | 60 % | The offer's keywords (catalog, soft skills and your profile's requirements that the offer cites) that your CV also cites, weighted by how much the offer asks for them: requirement or title 10, nice-to-have 7, only mentioned 5 (`term_demand`). Not computed with a summary card |
| Position | 15 % | What share of the words in the offer's title appear in your CV, compared by stem (“ingeniero”, “ingeniera”) |
| Structure | 25 % | How many standard sections your CV has with content (summary, experience —counts double—, education, languages and skills) |

Then each **knock-out requirement** you do not meet (`knockout_criteria`) multiplies the result: **experience** by the years you lack (up to 1 year, ×0.85; 2 years, ×0.7; 3 or more, ×0.6, because “2 years” offers usually accept 1 and from 3 the filter usually does reject), and **education** (if you state it) and **languages**, ×0.6 each. If the offer is complete but cites **no known technical keyword** (soft skills do not count, because any offer cites them), it is not in your field or uses vocabulary the catalog does not have: the keywords part cannot be measured and the result **does not go above 44 %**, with low reliability; without this, the CV structure would put offers that have nothing to do with you at the top. The verdict is *likely* from 70 %, *possible* from 45 % and *unlikely* below. The **reliability** is high with a full description and four or more keywords, medium with a full description and few, and low with a summary card. The calculation takes about 12 ms per offer and runs in the background, in batches of 12, to fill the table's **ATS** column without blocking the window; it is stored per offer and profile fingerprint, and redone if the profile changes.

The text read from your CV is the base CV built from the profile plus, if you uploaded one, the text of your CV (plain text, Markdown, Word and OpenDocument; a PDF is not read). It is shown in the Radar tab with the keywords your CV does not cite, and the percentage and those words are also passed to the AI assistant in `oferta.md`. Everything is local: nothing is sent anywhere.

## AI assistant for the CV (`assistant.py`, `cv.py`, `ui/assistant_window.py`)

It uses no API or Apify: it opens **your own AI CLI** in an embedded terminal (VTE) with your session, like Comic Identify's assistant.

- **Command:** a template with `{prompt}` (`claude {prompt}` by default, also `codex {prompt}` or `opencode --prompt {prompt}`), split with `shlex` and launched from your interactive shell (`$SHELL -ic exec …`) so it finds CLIs that are only on the `PATH` of your `~/.bashrc`. Stored in `settings.json` (`assistant`).
- **Message:** editable in Preferences (`assistant_prompt`; the default is not frozen). It accepts `{offer}`, `{cv}`, `{upload}` and `{output}`: it asks to tailor the CV to the offer without inventing anything, in one column and with standard ATS sections, and to write `cv-adaptado.md`.
- **Working folder per offer** (`~/.local/share/grepleo/cv/<offer>/`): `oferta.md` (description and how your profile fits, with the ✓/✗/? criteria), `cv-base.md` (the CV built from the profile: summary, experience, education, languages and skills), `cv-subido.<ext>` (copy of the CV you chose) and the result. The session does not see your projects. The previous result is set aside as `cv-adaptado-<date>.md`.
- **Result:** the window checks whether `cv-adaptado.md` exists and offers **Save CV as…** (Markdown as is, or self-contained printable HTML via `markdown_to_html`, with all text escaped) and **Open folder**.
- When the window is closed with the CLI alive, the window **is hidden and not destroyed** until the CLI has exited (or 8 s pass): the CLI gets SIGHUP right away and, if it ignores it, SIGTERM after 1.5 s and SIGKILL after 4 s, only if it is still the leader of the session that launched the terminal. Destroying the terminal with its process alive let the “child-exited” notice reach an already freed object and the application crashed (*segmentation fault*). When the application is closed, `AssistantWindow.shutdown()` ends the CLI immediately (without waiting for the event loop).
- It needs `gir1.2-vte-3.91` (recommended by the package); without it the button says what to install.

## Local data

- Settings: `~/.config/grepleo/settings.json` (language, theme, maximum spend —default $1— and the offer panel's tab).
- Database: `~/.local/share/grepleo/grepleo.db` (profiles, searches, offers, results and each offer's follow-up: notes, reminder, stage, next steps and history in the `events` table, and the locations already looked up for the map in `geocache`). When a database from before per-skill levels is opened, a copy is left (`grepleo.db.antes-de-niveles`) and the profiles are migrated.
- The Apify token goes to the **system keyring** (service `grepleo`), never to a file.

## Spending control

Before searching, the cost is estimated from the number of offers per source; above $0.25 confirmation is
requested. The per-search cap (Preferences, $0.1 to $50) is split across the chosen sources and, when an estimate
would exceed it, **reduces the number of offers requested** from that source (5 to 500 per source, 50 by default).

## Incremental searches

`incremental.py` decides whether a repeated search can ask for new offers only: the query has to be the same
(words, location and "Remote only", ignoring case and accents), the chosen sources have to be among those of the
previous search and the "last search" must have a date. The date window is the shortest one that covers the elapsed
time, with a margin: "day" up to 22 hours, "week" up to 6 days and "month" up to 13 (which is 14 or 15 days on
InfoJobs and Indeed); beyond that coverage isn't guaranteed and a full search is run. New offers are merged with
the stored ones (`merge_jobs` prefers the one with the full description) and those older than 60 days are dropped,
except favourites and applied ones. The estimated maximum cost doesn't change, because the number of new offers is
unknown, but the Actors charge per offer returned.

## Export

The HTML report is a single self-contained file, with escaped text, only `http(s)` links and a small filter. In
the CSV, cells that would start with `=`, `+`, `-` or `@` are neutralised against formula injection.

See also: [File structure](en-01-6-file-structure).
