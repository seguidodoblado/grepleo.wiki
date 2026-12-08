# Product description

**Grepleo** is a desktop application for Debian and derivatives (GTK 4 + PyGObject) that searches job offers on
**InfoJobs, Indeed, LinkedIn, Tecnoempleo and Michael Page** and checks, offer by offer, **which criteria of your profile you meet**.

## The problem it solves

Searching the same position on several portals gives long, repeated lists, and each offer has to be read in full to
know whether it fits. Grepleo runs the search once, merges the duplicates and tells you, for each offer, what you
meet (✓), what you don't (✗) and what cannot be known (?).

## What it does

- **One search, five sources**: position or keywords, location, publication date and remote only. InfoJobs, Indeed, LinkedIn and Tecnoempleo are queried
  with community *Actors* from [Apify](https://apify.com/) and Michael Page directly on its website; offers repeated across portals are merged.
- **Local rule-based evaluation** against your profile: what each offer asks for against what you master (with synonyms and credit for similar tools),
  experience, studies, languages with level, minimum salary, work mode, location and what you'd rather not find.
  Result: a **High, Medium, Low or No data** fit.
- **Honest about what is missing**: a summary card has no full description; what can't be checked stays "?" and
  never counts against you.
- **Several profiles** and **saved searches**; mark each offer as favourite, applied or discarded.
- **Your skills with a level**: each skill with a level from 0 to 10 that you set in a window with the level scale in view, grouped into topic radars.
- **Radars and ATS**: on each offer, your radars against what it asks (with overlap percentage and legend), and an explained estimate of whether your CV would pass the ATS filter.
- **Follow-up and CV**: process stage, next steps, history, reminder and notes per offer, and an assistant that tailors your CV to the offer with your own AI.
- **Overview**: which requirements repeat across the sample, what you lack most often, your strengths and conclusions with bars.
- **Market**: your radars against what the offers you see ask for on average (also only the high, medium or low fit ones, for a study plan).
- **Map**: the offers as points on an OpenStreetMap map, light or dark, in the colour of their fit.
- **Export** to a self-contained HTML report or a CSV table.
- **Spending control** on Apify: an estimate before searching, confirmation when high, and a cap per search.

## What it does not do

- It doesn't understand sentences or context: the evaluation works on words and synonyms. An AI evaluation is
  planned for a future version.
- It doesn't apply for you or send anything to the portals.
- It has no server, account or sync: everything lives on your computer.

## Who it is for

Anyone looking for a specific position who wants to compare many offers against their own criteria. It is a
personal project with public code, licensed under PolyForm Noncommercial 1.0.0 (free for noncommercial use).

See also: [User interface](en-01-2-user-interface), [Usage guide](en-01-5-usage-guide).
