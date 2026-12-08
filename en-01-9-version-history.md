# Version history

The full detail is in the repository's [`CHANGELOG.md`](https://github.com/seguidodoblado/grepleo/blob/main/CHANGELOG.md) (in Spanish).

## 0.1.1 (2026-12-08)

- Fixed dead-key accents left floating in text fields with IBus and GTK 4.
- Automated interface tests, with their own CI job.
- Repeated calculations (fit, radars, gaps and ATS) are now memoised to run faster.
- The logo moves to `src/grepleo/assets/`.
- Repository documents in a single file with Spanish and English, and a new licensing clause for contributions.

## 0.1.0 (2026-11-05)

First version:

- Search on InfoJobs, Indeed, LinkedIn and Tecnoempleo with Apify Actors and on Michael Page read directly from its website, with repeated offers merged and incremental searches (“new offers only”).
- Profiles with **skills that have their own level** (“Skills” window with the level scale) and evaluation with local rules over what each offer asks for, with partial credit for level and for similar tools (✓, ◐, ✗, ?, High, Medium or Low fit).
- Skills radars per offer (the general one and the topic ones, with minimap and legend), ATS compatibility estimate and a CV assistant with your own AI.
- Per-offer follow-up (stage, next steps, history, reminder and notes) and formatted offer text.
- Overview (with “What you lack most often”, “Your strengths” and bars), **Market** (with a study plan) and an OpenStreetMap **Map** in the fit colour.
- Saved searches, per-offer state and a local database, with automatic profile migration.
- Export to an HTML report and to CSV.
- Spending control on Apify and the token in the system keyring.
- Spanish and English with a language selector, System/Light/Dark theme, `.deb` package, CI and CD.

## Planned

- AI evaluation as a second module, to understand sentences and context as well as words.
