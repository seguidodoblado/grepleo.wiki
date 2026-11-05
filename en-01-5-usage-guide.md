# Usage guide

## First time

1. Save your Apify token in **Preferences** (see [Installation & setup](en-01-4-installation-and-setup)).
2. Create your profile with **New** next to the *Profile* dropdown.
3. Type the position in *Position or keywords*, choose location and sources, and press **Search**.

## Creating a profile

- **Skills and levels**: the “Edit skills and levels…” button opens a window (which can be maximized) where each skill has its **name**, its **synonyms** (separated by commas) and a **slider from 0 to 10**. On the right, the **level scale** always in view, highlighting the band of the one you move: the key question is “would I apply to an offer that asks for it as a requirement and defend it in the interview?” (7 fully covers what is asked as “nice to have”, 8 covers a requirement). On the left, the **groups**: the topic radars (Cloud, Languages…, 3 to 8 skills), “Other skills” and the soft ones; you can add radars, propose radars from what you already have, remove one, raise or lower all the group's by a point and add skills from the catalogue of usual technologies. The **soft skills** have their own scale (practice and examples, not tools), which replaces the technical one when you choose their group: with 6 or more they fully cover what an offer asks. It warns if a skill is in two groups.
- **I'd rather not find**: what subtracts (for example `on-call`).
- **Years of experience**, **studies** (Not specified, Vocational, Degree, Master) and **languages** with level A1–C2
  (`English C1, French B1`).
- **Minimum salary**, gross annual in euros (0 = doesn't matter).
- Accepted **work modes** (none checked = any) and acceptable **locations**, comma-separated.
- **Offer types**: `Name: word, word`, one per line. An offer gets the type if its title or text mentions any of
  those words (for example `Data PO: data, BI`).

You can have several profiles (for example one per position) and switch between them without searching again:
offers are re-evaluated instantly.

## Searching

- **Offers per source** go from 5 to 500 (50 by default). **Date** and **Remote only** apply to every source.
- The **estimated cost** is shown below the form. Above $0.25 confirmation is requested.
- If a source fails (token, balance, Apify limit or the Actor itself), the others carry on and you are told.
- **New offers only** (on by default): if you repeat a search with the same words, location, "Remote only" and
  sources, Grepleo asks only for what has been published since last time and adds it to what you already had, so it
  spends less on Apify. It uses the shortest date window that covers the elapsed time (24 hours, a week or two
  weeks); if more time has passed, it runs a full search. If you already chose a shorter date, yours wins. When it
  finishes it says how many offers are new. Offers older than 60 days are dropped from the list, except favourites
  and applied ones. Untick it to ask for everything again.
- **Save** keeps the search under a name to repeat it; the last search is restored on startup.

## Reading the results

- **✓** the criterion is met, **◐** you cover it in part (your level is lower than asked, or you have something similar: another cloud, another CI/CD…), **✗** it isn't, **?** it can't be known (the offer doesn't say, or it is a summary card).
- The criteria are **what the offer asks for**: each technology it mentions, with more weight if it asks for it as a requirement. What you have and the offer does not mention does not count against you, and a gap **subtracts but does not rule out**: companies ask for ideal profiles and then give way.
- **High fit** (≥ 80 %), **Medium** (≥ 55 %) and **Low**. **No data**: nothing to check. Hovering over the fit shows what you lack most.
- A **summary card** (an offer whose source does not bring the full description) has none: its requirements stay "?" and don't count against you.
- Mark each offer as **Favourite**, **Applied** or **Discarded**; by default the **candidates** (every offer you haven't discarded) are shown.
- **Tailoring your CV to an offer**: fill in the **Curriculum vitae** section of your profile (or choose a CV you already have), pick the offer and press **Tailor CV**. A window opens with a terminal running your AI CLI (`claude` by default; set it in Preferences with `{prompt}`, for example `codex {prompt}` or `opencode --prompt {prompt}`) with a defined message: tailor your base CV to the offer without inventing anything, in an ATS-friendly format, and write it to `cv-adaptado.md`. When it exists, **Save CV as…** saves it as Markdown or as an `.html` page to print or save as PDF from the browser; **Open folder** opens that offer's folder, where previous versions are kept. The message is edited in Preferences and can be reset. It needs `gir1.2-vte-3.91`.
- **Follow-up of each offer** (the “Follow-up” and “Notes” tabs of the panel): choose the **process stage** (in progress, final stage, offer received, hired, suspended, rejected or withdrawn), write the **next steps** and record in the **history** every contact, interview, test or exam with its date and details (they can be edited and deleted). With **Remind me on** you pick a day (or “Tomorrow”, “In 3 days”, “In a week”) and when the application opens you are told about the reminders that are due. The “Notes” tab is a free box. Everything saves itself and is not included in the reports. The table shows the stage below the status, marks offers with anything written with an icon (and an alarm when the reminder is due), and the **Open process** and **With notes or follow-up** filters gather them.

## Overview

It counts the requirements of your catalogue over offers with a full description and writes conclusions: the most
requested, what you know that no offer mentions, what you master that few offers mention, fit distribution, remote and salary. Summary cards are left out of these counts. The conclusions go in a blue box at the bottom, with the first line highlighted.

**What you lack most often** lists what your offers ask for and you do not cover **with the same calculation as the fit**: what you do not have, what you cover in part (your level is lower or you have something similar) and what you do not fully cover; having the platform (AWS for EC2) or a generic term covered (Terraform for “IaC”) does not count as a gap. What the high and medium fit offers repeat most comes first, with how many ask for it as a requirement. It is computed in the background and only counts offers with a full description. It is a red card with one bar per item: training in the first ones is what would raise your fit the most.

**Your strengths** is the opposite green card: what you already have (radar items at level 7 or more and your hard skills) ordered by how many offers ask for it, so you highlight it in your CV and in interviews. “CI” and “CD” listed separately count as “CI/CD”.

## Market

The **Market** tab shows your radars against what the offers in the list ask for on average (change the filters in “Offers” and open it again). With the selector you can keep only the high or medium fit ones, or only the **low fit** ones: the radars and their “What you lack most” legend then show everything you would have to learn to reach the offers you do not reach today (your study plan). It shows on which topics you fall short as a whole and which radars are worth keeping: one whose polygon is almost a dot hardly appears in the offers.

## Study plan

Each row is coloured by the **share of offers that ask for it**, compared with the highest: **red** from 2/3 (most asked for), **orange** from 1/3 and **green** below.

Press **Study** next to a skill you lack (in the Overview's “What you lack most often” or in Market's study plan): you see the official certifications of that topic and links that search courses on Udemy and Coursera, in Spanish and English. The certifications table was reviewed in November 2026; check on the official link that it is still current. To see everything you would have to learn to reach the offers that do not fit you today, choose **Only low fit** in Market.

## Map

The **Map** tab puts the offers in the list on a map (change the filters in “Offers” and open it again). The first time new locations are seen, they are looked up in the background in Nominatim (one per second, so with many distinct locations it takes a few minutes, and next time they are already stored). The points appear as they are found. The colour is the point's best fit and the number is how many offers are there.

## Exporting

**Export → HTML report…** produces a single file that opens in any browser and can be sent on; **CSV table…** a
sheet for your spreadsheet program. **What is shown now** is exported, with the filters applied.

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
