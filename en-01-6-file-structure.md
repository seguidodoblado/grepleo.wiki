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
│   ├── panorama.py          # Most requested requirements and conclusions
│   ├── storage.py           # SQLite: profiles, searches, offers and results
│   ├── report.py            # HTML and CSV export
│   ├── secrets.py           # Apify token in the keyring
│   ├── sources/
│   │   ├── __init__.py      # SOURCES, plan_search() and run_search()
│   │   ├── apify.py         # Apify client and its errors
│   │   ├── base.py          # Source, SearchQuery, salary and date normalisation
│   │   └── infojobs.py, indeed.py, linkedin.py
│   ├── i18n/                # gettext: install(), _() and ngettext(); compiled .mo (not versioned)
│   └── ui/                  # Everything that imports GTK
│       ├── gui.py           # Main window, table, detail, Overview and export
│       ├── profile_dialog.py, preferences.py, common.py, theming.py
├── tests/                   # conftest and one test file per module
├── po/                      # grepleo.pot, en.po, README.md
├── debian/                  # changelog, control, copyright, postinst, rules, launcher, .desktop and man pages
├── build-deb.sh, i18n-extract.sh, i18n-compile.sh
├── .github/workflows/       # ci.yml and cd.yml
├── grepleo.svg, pyproject.toml
├── README.md, README.en.md, CHANGELOG.md, PRIVACY.md, PRIVACY.en.md
└── COPYING, CONTRIBUTING, SECURITY and SUPPORT (.md and .en.md), CODE_OF_CONDUCT.md (bilingual)
```

Outside the repository, on your computer: `~/.config/grepleo/settings.json`, `~/.local/share/grepleo/grepleo.db` and
the token in the system keyring.

See also: [Technical specifications](en-01-3-technical-specifications).
