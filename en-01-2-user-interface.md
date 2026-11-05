# User interface

## Main window

From top to bottom:

1. **Header bar**: the main menu (**Preferences** and **About Grepleo**) and the **Export** menu (HTML report or
   CSV table of what is shown now).
2. **Profile** (dropdown with **New**, **Edit** and **Delete**) and **saved searches** (dropdown with **Save** and
   delete). The "(New search)" entry clears the form, and the last search is restored on startup.
3. **Search form**: *Position or keywords*, location, publication date (any, last 24 hours, last week, last month),
   **Remote only**, offers per source, the source checkboxes (each with its icon) and the **Search** button.
   The **estimated cost** on Apify is shown below.
4. **"Offers", "Overview", "Market" and "Map" tabs.**

## Offers

- **Table** on the left, with company and position, location and work mode, salary, **fit** (High/Medium/Low/No
  data, with the weighted score that sorts the table, for example “62 %”; hovering shows the count of criteria, for example `4/6`), state and the source's icon (its name shows on hover). Scrollbars are wide and always visible. The
  whole row takes the fit's colour (green, orange or red) and it sorts by any column; by default, from best to
  worst fit.
- **Filters**: free text (company, position or requirement), fit, **ATS** (likely, possible or unlikely), **work mode** (all, remote, hybrid, on-site or not stated), type and state (candidates, all, favourites, applied,
  discarded, with notes or reminder). The counter shows "X of Y offers".
- **ATS column**: each offer's estimated ATS compatibility, filled in the background right after the list loads (it shows “…” until then). You can **sort** by it to see at the top the offers where your CV is most likely to pass the filter, and hovering shows the verdict and the reliability. The profile editor warns if in **Languages** you type a bare level (“A2”), which would be stored as a language called “A2”: write “English A2”.
- **Side panel** on the right, with the selected offer. At the top, always in view, the buttons (**Favourite**,
  **Applied**, **Discard** or **Remove mark**, **Tailor CV** (opens the terminal with your AI) and **Open offer** in the browser). Below, a text you can select
  and copy, with:
  - the title, company, location and work mode, and a line with the salary, experience, contract, studies and date;
  - the **fit** in its colour, the offer type and the **summary card** or **possibly closed** notices (an
    **estimated salary** is marked in the data line);
  - the **criteria** in three groups (**hard skills**, **soft skills** and **conditions**: experience, education, salary, work mode and location), one per line, with ✓ / ✗ / ? in colour and the reason (what is met in green and what is not in red, text included); whatever is not met is shown in red, and a missing **must-have** requirement has its whole line highlighted in red;
  - the **full description**, uncut, split into sections (Requirements, Nice to have, We offer…) and bullets, with
    **what you ask for in your profile highlighted in green** and **what you'd rather avoid in red**.

  Below the buttons, the panel has **four tabs** (the last one you used is remembered; a dot on “Follow-up” and “Notes” warns that the offer has something written):
  - **Offer**: the text described above.
  - **Radar**: the **skills radars**, one below another with scrolling. At the top, the **overall overlap** and a **minimap** with one thumbnail per radar (the general one first and a bit larger), with its name and its overlap, coloured green, orange or red and grey if the offer asks for nothing of that topic; clicking a thumbnail scrolls down to its radar. Each radar sits in its own **card**, with a border in the colour of its overlap (the one of its thumbnail), a large title and the overlap as a label. Then, the **overall overlap** (how much of what the offer asks you cover with your levels: more overlap, better chances of fit) and, for each radar, a polygon with your profile filled in (the colour intensifies towards the edges) and, overlaid with a dashed outline in the fit colour, what the offer asks for, with its own overlap percentage. The first is the **general** one (technical, soft, experience, languages and studies); the following are your profile's **radars by topic**. An axis the offer does not let us know carries a “?”. Hover to see the values. Each radar has a **side legend** (below if the panel is narrow) that explains it in words: what each polygon is, how many points you cover of those the offer asks for and, axis by axis, what you have, what it asks and why, whether you cover it (green ✓) or by how much you fall short (red ✗), and what you lack most. At the very top, the offer's **estimated ATS compatibility**: the percentage with its bar, the verdict (likely, possible or unlikely), the reliability, where it comes from (keywords, position, CV structure and knock-out requirements), the keywords your CV does not cite and which CV was read. The **Offer** tab also shows “ATS ≈ X %” next to the fit.
  - **Follow-up**: the **process stage** (no process, in progress, final stage, offer received, hired, process suspended, rejected by the company or withdrawn by you), the **reminder** (“Remind me on”, with a calendar and shortcuts), the **next steps** box and the **history**: each entry has a date, a type (contact, interview, test or exam, offer, other) and details, and can be edited or deleted. Everything saves itself.
  - **Notes**: a free-text box for the offer, which also saves itself.
  The **Notes** column of the table shows an icon if the offer has anything written (notes, stage, next steps,
  history or reminder), and an alarm if the reminder is due today or earlier. The **Status** column shows the process stage below it.
  The border between the table and the panel can be dragged.
## Overview
Bars with the most requested requirements **over offers with a full description only**, and below them conclusions
written by counting: the most requested, what you know that no offer mentions, what you master that few offers mention, the fit distribution, how many offers are remote and
how many publish a salary. Between the bars and the conclusions, two cards computed in the background: a red gradient one, **What you lack most often** (what your offers ask for and you do not cover), and a green one, **Your strengths** (what you already have and they ask for most), with a bar and the number of offers per item. At the bottom, in a blue information box, the conclusions about the sample with the first one highlighted; the counts (the most requested, the fit, salary and remote) have progress bars.
## Market

Your radars (the general one and the topic ones) against what **the offers you see ask for on average** (or only the high or medium fit ones, or only the **low fit** ones, with the selector at the top: what you lack to reach those offers is your study plan). At the top, how much of what they ask for you cover; then the thumbnail minimap and one card per radar with its legend. Each axis' demand is the average **among the offers that ask for it**, and the axis note says in what percentage of offers it appears. That percentage is also the axis' weight in the overlap: what few offers ask for weighs little. Below, a collapsible **breakdown by offer**: a table with one row per offer (from the one you cover most to the least, or as you sort by clicking a header), with its fit, the overall overlap and the overlap in each radar, and the header fixed while scrolling; clicking an offer takes you to it in the list. It is computed in the background when the tab is opened (the breakdown, when unfolded); filters are changed in “Offers”.

## Study plan

In the Overview gaps and in Market's **“Study plan”** fold (open with the “Only low fit” filter), each skill you lack has a **“Study”** button: its **official certifications** (linking to the issuer's page) and **topic searches on Udemy and Coursera, in Spanish and English**. Market's plan ranks what is most worth strengthening: the axes of your radars where what the offers ask exceeds your level, by how many ask and the distance. No specific courses are recommended and the links open in the browser.

## Map

The offers you see in the list, as **points on an OpenStreetMap map**, light or dark according to the theme (in the dark one the images are inverted and the points keep their colour). Each point is a location and takes the **colour of the best fit** of its offers (green, orange, red or grey if there is no data); if there are several, it shows how many. The point's **shape** is the work mode of most of its offers (circle on-site or no data, rounded square hybrid, ring remote) and a legend in the corner explains it. Clicking a point shows the list of its offers (best fit first) and choosing one takes you back to “Offers” with it selected. At the top, how many offers are on the map, how many have no location (remote or no data) and the progress of the location lookup. It needs the `gir1.2-shumate-1.0` package; without it, the tab says what to install.

## Profile editor
Name, who you are, years of experience, studies (Not specified, Vocational, Degree, Master), languages with level
A1–C2, minimum gross annual salary, **skills and levels** (a button opens the “Skills” window, see below), what you'd rather not find, accepted work modes,
locations, offer types and notes, and a **Curriculum vitae** section (full name, email, phone, **professional profiles** (LinkedIn, GitHub, GitLab, Stack Overflow, website, Behance, Medium and Bluesky, each with its icon and its box: just the username or paste the address, which cleans itself up and warns if it is from another platform) and other links —one per line—, which the base CV joins on a single line with their name and separated by “ · ”, work experience, education and, optionally, a CV you already have). The **“Skills and levels”** window (independent and maximizable) has three areas: on the left the **groups** (the topic radars, “Other skills” and the soft ones, with buttons to add a radar, propose radars from what you already have and remove one); in the middle the **group's skills** (each with its name, synonyms and a slider from 0 to 10 with the level and its meaning, “−1/+1 to all”, add one or from the catalogue and a warning for repeated ones); and on the right the **level scale** with the key question, highlighting the band of the level you move, and the group's radar preview. The general radar's axes are no longer set by hand: **Technical** and **Soft** are computed from what you cover of what each offer cites (the axis is capped at 10: “cites 10 or more”) and the rest comes from the profile data. The window is independent and can be **maximized** (with the button in its title bar) or resized; while it is open, the main one is blocked: the text boxes grow with it and the Cancel and Save buttons always stay in view. Details in the [Usage guide](en-01-5-usage-guide).
## Preferences
Language (System, Español, English), theme (System, Light, Dark), Apify token (with **Check connection** and
**Forget token**) and maximum spend per search. Language and theme apply **after restarting** the application, and
Grepleo restarts itself when you accept.
See also: [Technical specifications](en-01-3-technical-specifications).