# User interface

## Main window

From top to bottom:

1. **Header bar**: the main menu (**Preferences** and **About Grepleo**) and the **Export** menu (HTML report or
   CSV table of what is shown now).
2. **Profile** (dropdown with **New**, **Edit** and **Delete**) and **saved searches** (dropdown with **Save** and
   delete). The "(New search)" entry clears the form, and the last search is restored on startup.
3. **Search form**: *Position or keywords*, location, publication date (any, last 24 hours, last week, last month),
   **Remote only**, offers per source, the InfoJobs, Indeed and LinkedIn checkboxes and the **Search** button.
   The **estimated cost** on Apify is shown below.
4. **"Offers" and "Overview" tabs.**

## Offers

- **Table** with company and position, offer type, **fit** (High/Medium/Low/No data), criteria met (for example
  `4/6`), source and date. It sorts by any column.
- **Filters**: free text (company, position or requirement), fit, type and state (active, all, favourites, applied,
  discarded). The counter shows "X of Y offers".
- **Detail** of the selected offer: the list of criteria with ✓ / ✗ / ? and the reason for each, the profile it was
  evaluated with, the **summary card** or **possibly closed** notice and the **estimated salary** when the portal
  estimates it. Buttons to mark **Favourite**, **Applied**, **Discard**, **Remove mark** and **Open offer** in the browser.

## Overview

Bars with the most requested requirements **over offers with a full description only**, and below them conclusions
written by counting: the most requested, what nobody asks for, the fit distribution, how many offers are remote and
how many publish a salary.

## Profile editor

Name, who you are, years of experience, studies (Not specified, Vocational, Degree, Master), languages with level
A1–C2, minimum gross annual salary, must-haves, nice-to-haves, what you'd rather not find, accepted work modes,
locations, offer types and notes. Details in the [Usage guide](en-01-5-usage-guide).

## Preferences

Language (System, Español, English), theme (System, Light, Dark), Apify token (with **Check connection** and
**Forget token**) and maximum spend per search. Language and theme apply **after restarting** the application, and
Grepleo restarts itself when you accept.

See also: [Technical specifications](en-01-3-technical-specifications).
