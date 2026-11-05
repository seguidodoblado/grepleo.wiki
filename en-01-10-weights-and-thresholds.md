# Weights and thresholds

Every number that decides something in Grepleo, in one place: what each thing is worth, where the number comes from
and where to change it. The **Origin** column says how it was set: **Judgement** (a reasoned design decision) or
**Calibrated** (tuned by looking at the distribution over real offers). For the explanation of each calculation, see [Technical specifications](en-01-3-technical-specifications).

---

## 1. What the offer asks for (`radar.py`)

This is the "demand" scale used by the fit, the ATS estimate, the radars and the gaps. For each element (a
technology with its synonyms) the program looks at where and how it appears in the offer:

| Value | Constant | When | Origin |
|---|---|---|---|
| **10** | `DEMAND_REQUIRED` | It is in the offer's title, or under a heading or in a line with a mandatory cue (*imprescindible, indispensable, obligatorio, requisito, requirement, necesario, must, se requiere, mínimo, excluyente, buscamos, qualification*) | Judgement |
| **7** | `DEMAND_NICE` | It appears under a nice-to-have cue (*valorable, desea, nice to have, plus, bonus, opcional, preferible, se aprecia, ideal, suma*). Soft beats hard: "desirable requirements" is 7 | Judgement |
| **5** | `DEMAND_MENTIONED` | It appears, but with no cue | Judgement |
| **0** | — | It does not appear and the offer has the full description | — |
| **?** | — | It does not appear but it is a summary card: it cannot be known | — |

- A line's cue only counts if it is a bullet or shorter than 200 characters; a heading sets the cue for everything
  after it.
- In the **fit**, what a summary card cites is taken as a requirement (10): what the source gives in those cards are
  the minimums.

---

## 2. Fit (`matching.py`)

The score is `Σ (weight × credit) / Σ weight`, over the criteria that can be decided ("?" ones do not count).

### Weight of each criterion

| Criterion | Weight | Constant | Origin |
|---|---|---|---|
| Technology asked as a requirement (10) | 3 | `W_REQUIRED` | Judgement |
| Technology asked as nice-to-have (7) | 2 | `W_NICE_ASK` | Judgement |
| Technology only mentioned (5) | 1 | `W_MENTIONED` | Judgement |
| Soft skill asked | 1 | `W_SOFT` | Judgement |
| Something you prefer to avoid and appears | 2 | `W_AVOID` | Judgement |
| Experience | 3 | `W_EXPERIENCE` | Judgement |
| Role level (when no years are given) | 3 | `W_EXPERIENCE` | Judgement |
| Salary · work mode · location | 2 each | `W_SALARY`, `W_WORK_MODE`, `W_LOCATION` | Judgement |
| Languages (one per language asked) | 2 | `W_LANGUAGE` | Judgement |
| Studies | 1 | `W_STUDIES` | Judgement |

### Credit: how much of each criterion you cover (0 to 1)

| Case | Credit | Constant | Origin |
|---|---|---|---|
| You have the skill | `min(your level, asked) / asked`; **from 0.8 it counts as fully covered (1)** | `FULL_CREDIT` = 0.8 | Judgement |
| Your level for a skill in your lists | its **own level** (0 to 10), which you set in the “Skills” window; with none, 10 if you mastered it and 7 if you knew it | `Profile.skill_levels` | Judgement |
| A soft skill asked | `min(your level, 7) / 7`; from 0.8 (level 6) fully covered | `SOFT_DEMAND` = 7 | Judgement |
| Your level for an element of a topic radar | that axis' level (it overrides the above) | — | Judgement |
| You have the platform or base of what is asked (AWS for EC2, Git for GitHub…) | the base's credit × **0.9** | `PARENT_FACTOR` = 0.9 | Judgement |
| You have something similar (another cloud, another CI/CD…) | the similar one's credit × **0.6** | `SIMILAR_FACTOR` = 0.6 | Judgement |
| A generic term is asked (“Cloud”, “IaC”, “CI/CD”) | any of its specific ones covers it, at that one's level; “CI” and “CD” separately cover “CI/CD” | `UMBRELLAS` | Judgement |
| You do not have it | 0 | — | — |
| Experience: you lack **1 year** | **0.6** | `EXPERIENCE_CREDIT` | Judgement |
| Experience: you lack **2 years** | **0.3** | `EXPERIENCE_CREDIT` | Judgement |
| Experience: you lack **3 or more** | 0 | — | Judgement |
| Role level: the title says “Senior”, “Lead”… | **5 years** are assumed (`SENIOR_YEARS`) and the same experience credit applies | `SENIOR_YEARS` = 5 | Judgement |
| Role level: the title says “Junior”, “Trainee”… | 1 | — | Judgement |

The groups of similar tools, platforms with their services and generic terms are in `similar.py`
(`SIMILAR_GROUPS`, `PARENTS`, `UMBRELLAS`).

### Fit bands

| Band | Score | Constant | Origin |
|---|---|---|---|
| **High** | ≥ 0.80 | `HIGH_SCORE` | Calibrated |
| **Medium** | ≥ 0.55 | `MEDIUM_SCORE` | Calibrated |
| **Low** | the rest | — | — |
| **No data** | no criterion could be decided | — | — |

- **Minimum evidence** (`EVIDENCE` = 6, Judgement): if what the offer asks for in skills weighs less than 6, the
  difference is added to the denominator as not covered. So an offer that barely specifies anything is not High on its
  conditions alone (work mode, location…).
- **Calibrated** means that, with 232 real offers, these values gave a distribution of about **19 % High, 55 % Medium
  and 25 % Low**.
- A gap **subtracts but does not fix** the fit: there is no longer a cap for missing a requirement.

---

## 3. ATS estimate (`ats.py`)

| Part | Weight | How it is measured | Constant |
|---|---|---|---|
| Keywords | **60 %** | The offer's keywords that your CV mentions, weighted by how much the offer asks for them (10, 7 or 5) | `W_KEYWORDS` |
| Position | **15 %** | Which share of the words of the offer's title appear in your CV (by stem) | `W_TITLE` |
| Structure | **25 %** | `(summary or years + 2 × experience + education + languages + skills) / 6` | `W_FORMAT` |

Origin of the 60/15/25 split: Judgement. If a part cannot be measured, the rest are shared among the ones that can.

### Discounts for knock-out requirements (they multiply)

| Case | Factor | Constant | Origin |
|---|---|---|---|
| Experience: you lack up to **1 year** | × 0.85 | `EXPERIENCE_FACTORS` | Judgement |
| Experience: you lack **2 years** | × 0.70 | `EXPERIENCE_FACTORS` | Judgement |
| Experience: you lack **3 or more** | × 0.60 | `KNOCKOUT_FACTOR` | Judgement |
| A study level or language you do not meet (each) | × 0.60 | `KNOCKOUT_FACTOR` | Judgement |

### Bands, reliability and cap

| What | Value | Constant |
|---|---|---|
| **Likely** to pass the filter | ≥ 70 % | `LIKELY` |
| **Possible** | ≥ 45 % | `POSSIBLE` |
| **Unlikely** | < 45 % | — |
| **High** reliability | full description and **4 or more** recognised keywords | — |
| **Medium** reliability | full description with fewer | — |
| **Low** reliability | summary card, or no technical keyword | — |
| **Cap** | a full offer with no technical keyword does not go over **44 %** (`POSSIBLE − 1`) | — |

---

## 4. Radars (`radar.py`, `ui/radar_minimap.py`)

### General radar: what each side of each axis measures (all 0 to 10)

| Axis | What the offer asks for | Your side |
|---|---|---|
| Technical | how many technologies it cites (**capped at 10**) | what you cover of them (with the fit's credit), at the height of what it asks |
| Soft | **2 ×** the soft skills it cites (capped at 10) | what you cover of them, at the height of what it asks |
| Experience | the years it asks for (capped at 10) | your years |
| Languages | the highest level it asks for × 10/6 (a language with no level counts as B1) | your best level × 10/6 |
| Studies | vocational 1, degree 2, master 3, × 10/3 (0 if the full offer asks for none) | your level × 10/3 |

There are no sliders any more: your side comes from your skills and the profile data. All of this is **Judgement**.

### Topic radars

| What | Value | Constant |
|---|---|---|
| Elements per radar | **3 to 8** | `MIN_AXES`, `MAX_AXES` |
| Level of a new element | 5 | `DEFAULT_LEVEL` |
| Overlap of a radar | `Σ min(your level, asked) / Σ asked`, only on the axes the offer asks for | — |
| Overall overlap | the same calculation with all the radars together | — |
| Minimum radius when drawing | 1.2 (so a 0 or a “?” does not collapse the polygon) | `MIN_DRAWN` |
| Legend: an axis is covered | your level ≥ what is asked; the gap is the difference; the 3 largest are listed | — |

### Minimap (`ui/radar_minimap.py`)

| Thumbnail colour | Overlap | Constant |
|---|---|---|
| Green | ≥ 75 % | `HIGH` |
| Orange | ≥ 45 % | `MEDIUM` |
| Red | < 45 % | — |
| Faded grey | the offer asks for nothing on that topic | — |

> **Note:** these thresholds (75 % and 45 %) differ from the fit's (80 % and 55 %). They are different measures: the
> overlap is how much of a radar you cover and the fit is the offer's overall score.

---

### Market (`market.py`)

| What | Value |
|---|---|
| An axis' demand | the **average among the offers that ask for it** (same 5, 7 and 10 scale) |
| An axis' weight in the overlap | the **share of offers that ask for it** (0 to 1): what few offers ask for weighs little |
| Overlap | `Σ min(your level, demand) × weight / Σ demand × weight` |
| Offers that count | only the ones with a full description, among the ones you see, only the high or medium fit ones or only the low fit ones |
| Colours | the minimap's (75 % and 45 %) |

---

## 5. Overview, gaps and strengths (`gaps.py`, `panorama.py`)

| What | Value | Constant |
|---|---|---|
| Gap: an offer that asks for it and the fit's credit does not reach “fully covered” | the same calculation as the fit (0.8; see section 2), no threshold of its own | `FULL_CREDIT` |
| Strength: a radar axis at level | **7** or more | `LOW_LEVEL` (`gaps.py`) |
| Rows of “What you lack most often” | 12 | `limit` of `find_gaps` |
| Rows of “Your strengths” | 8 | `limit` of `find_strengths` |
| Order of both | 1st the high or medium fit offers that ask for it, 2nd the ones that ask for it as a requirement, 3rd the total | — |
| Strength | a radar axis at level 7 or more, or a skill in “What you master” or “What you know” | — |
| Requirement bars | the 20 most cited | — |
| Conclusion “What you master and few offers mention” | what you master that appears in fewer than **20 %** of the offers with detail; the 6 least cited are named | `RARE_LISTED` (`panorama.py`) |

---

## 6. Other numbers

| What | Value | Where |
|---|---|---|
| ATS calculation for the table | in batches of **12** offers | `ATS_CHUNK` (`ui/gui.py`) |
| ATS filter | likely ≥ 70 · possible 45–70 · unlikely < 45 | `ATS_FILTERS` (`ui/gui.py`) |
| Confirming a search | if the estimated cost goes over **$0.25** | `CONFIRM_ABOVE_USD` (`ui/gui.py`) |
| “Only new offers” | covers up to 22 h (24 h), 6 days (week) or 13 days (month); beyond that, only-new is not requested | `_WINDOWS` (`incremental.py`) |
| Old offers | those posted more than **60 days** ago are removed, except the ones with a state or follow-up | `STALE_DAYS` (`incremental.py`) |
| Michael Page | 30 offers per page, 4 pages at most, 0.4 s between requests, 3 cards at a time; a description under 150 characters is a summary | `sources/michaelpage.py` |
| Offer text flattened into one line | it is split if the line exceeds **300** characters; glued words are only treated as a list if there are more than **3** breaks | `_FLAT_LINE`, `_MIN_LIST_BREAKS` (`detail.py`) |

---

## How to change a number

1. Find the constant in the table and in its file.
2. Change the value and run the tests (`pytest`): several check the distribution of the bands.
3. If it is the fit, compare before and after with a copy of your offers, as was done with the 19/55/25 distribution.
