# Usage guide

## First time

1. Save your Apify token in **Preferences** (see [Installation & setup](en-01-4-installation-and-setup)).
2. Create your profile with **New** next to the *Profile* dropdown.
3. Type the position in *Position or keywords*, choose location and sources, and press **Search**.

## Creating a profile

- **Must-haves**: one requirement per line. Synonyms are separated with `|`: `Power BI|powerbi|PBI`.
- **Nice-to-haves**: one requirement per line; they add up, but their absence doesn't rule an offer out.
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
- **Save** keeps the search under a name to repeat it; the last search is restored on startup.

## Reading the results

- **✓** the criterion is met, **✗** it isn't, **?** it can't be known (the offer doesn't say, or it is a summary card).
- **High fit**: scores high and no must-have is missing. **Medium** and **Low** by the rest. **No data**: nothing to check.
- A **summary card** (InfoJobs) has no full description: its requirements stay "?" and don't count against you.
- Mark each offer as **Favourite**, **Applied** or **Discarded**; by default active ones (not discarded) are shown.

## Overview

It counts the requirements of your catalogue over offers with a full description and writes conclusions: the most
requested, what nobody asks for, fit distribution, remote and salary. Summary cards are left out of these counts.

## Exporting

**Export → HTML report…** produces a single file that opens in any browser and can be sent on; **CSV table…** a
sheet for your spreadsheet program. **What is shown now** is exported, with the filters applied.

See also: [Troubleshooting](en-01-7-troubleshooting), [Glossary](en-01-8-glossary).
