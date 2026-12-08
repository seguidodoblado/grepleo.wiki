# File structure

```
grepleo/
├── src/grepleo/
│   ├── __init__.py          # Version
│   ├── __main__.py          # Startup: language from Settings → $LANGUAGE, i18n.install() and the interface
│   ├── settings.py          # settings.json: language, theme and maximum spend
│   ├── models.py            # Job, Evaluation, CriterionResult and the enums (work mode, fit, state…)
│   ├── textutil.py          # Normalisation, term matching, years, studies, languages and work mode
│   ├── profiles.py          # Profile, terms with synonyms and offer types
│   ├── matching.py          # evaluate(): ✓/✗/? criteria and fit
│   ├── geocode.py           # From an offer's written location to a point (Nominatim, cached) (no GTK)
│   ├── study.py             # Study plan: official certifications and course searches (no GTK)
│   ├── market.py            # The market map: radars against the offers' average demand (no GTK)
│   ├── panorama.py          # Most requested requirements and conclusions
│   ├── skills.py            # Your skills with a level and how much they cover of what an offer asks (no GTK)
│   ├── skills_edit.py       # The “Skills” window's groups and the level scale (no GTK)
│   ├── similar.py           # Similar tools and generic terms for the partial credit (no GTK)
│   ├── gaps.py              # What you lack most often and your strengths against the offers (no GTK)
│   ├── logsetup.py          # Error log and thread dump with SIGUSR1 (no GTK)
│   ├── links.py             # Professional profiles: platforms, address cleaning and CV links (no GTK)
│   ├── ats.py               # Estimate of whether the CV would pass an offer's ATS filter (no GTK)
│   ├── assistant.py         # AI assistant command and message and per-offer working folder (no GTK)
│   ├── cv.py                # The base CV from the profile, the offer as text and Markdown to HTML (no GTK)
│   ├── radar.py             # Radars: your level and what the offer asks per axis, overlap and proposals (no GTK)
│   ├── incremental.py       # Incremental searches: date window and dropping old offers
│   ├── detail.py            # An offer's text: sections, bullets and the profile terms to highlight
│   ├── storage.py           # SQLite: profiles, searches, offers and results
│   ├── report.py            # HTML and CSV export
│   ├── secrets.py           # Apify token in the keyring
│   ├── assets/              # grepleo.svg, the logo
│   ├── sources/
│   │   ├── __init__.py      # SOURCES, plan_search() and run_search()
│   │   ├── apify.py         # Apify client and its errors
│   │   ├── base.py          # Source, SearchQuery, salary and date normalisation
│   │   └── infojobs.py, indeed.py, linkedin.py, tecnoempleo.py, michaelpage.py
│   ├── i18n/                # gettext: install(), _() and ngettext(); compiled .mo (not versioned)
│   └── ui/                  # Everything that imports GTK
│       ├── gui.py           # Main window, table, detail, Overview and export
│       ├── detail_view.py   # The offer's side panel (a styled TextView)
│       ├── assistant_window.py # Embedded terminal with your AI CLI and CV saving
│       ├── radar_view.py    # A radar widget (Cairo)
│       ├── radar_minimap.py # The minimap: one thumbnail per radar with its overlap
│       ├── map_page.py      # The Map tab (libshumate)
│       ├── market_page.py   # The Market tab
│       ├── radar_panel.py   # The Radar tab: one radar per topic and the overall overlap
│       ├── radar_legend.py  # Each radar's side legend and the ATS box
│       ├── study_links.py   # The “Study” button
│       ├── skills_window.py # The “Skills” window: groups, sliders and level scale
│       ├── notes_panel.py   # The offer's notes, with deferred saving
│       ├── tracking_panel.py # The offer's stage, next steps, reminder and history
│       ├── date_picker.py   # Date picker with a calendar and shortcuts
│       ├── profile_dialog.py, preferences.py, common.py, theming.py
│       ├── __init__.py
│       └── icons/           # Source monograms and professional profile icons
├── tests/                   # conftest and one test file per module; test_gui.py launches the interface ones
│   └── gui/                 # Real interface: conftest.py, fakes.py and test_flows.py
├── po/                      # grepleo.pot, en.po, README.md
├── docs/                    # screenshot.png (README screenshot)
├── debian/                  # changelog, control, copyright, postinst, rules, launcher, .desktop and man pages
├── build-deb.sh, i18n-extract.sh, i18n-compile.sh
├── packaging/windows/       # PRUEBA-MSYS2.md: guide (in Spanish) for a Windows feasibility test (no installer)
├── .github/                 # workflows/ (ci.yml and cd.yml) and PULL_REQUEST_TEMPLATE.md
├── pyproject.toml
├── README.md, CHANGELOG.md, PRIVACY.md   # README and PRIVACY, with Spanish and English in the same file
└── COPYING, CONTRIBUTING.md, SECURITY.md, SUPPORT.md, CODE_OF_CONDUCT.md   # the community files are bilingual too, in a single file
```

Outside the repository, on your computer: `~/.config/grepleo/settings.json`, `~/.local/share/grepleo/grepleo.db` and
the token in the system keyring.

See also: [Technical specifications](en-01-3-technical-specifications).
