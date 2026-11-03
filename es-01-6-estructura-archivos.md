# Estructura de archivos

```
grepleo/
├── src/grepleo/
│   ├── __init__.py          # Versión
│   ├── __main__.py          # Arranque: idioma de Ajustes → $LANGUAGE, i18n.install() y la interfaz
│   ├── settings.py          # settings.json: idioma, tema y gasto máximo
│   ├── models.py            # Job, Evaluation, CriterionResult y los enumerados (modalidad, encaje, estado…)
│   ├── textutil.py          # Normalización, búsqueda de términos, años, estudios, idiomas y modalidad
│   ├── profiles.py          # Perfil, términos con sinónimos y tipos de oferta
│   ├── matching.py          # evaluate(): criterios ✓/✗/? y encaje
│   ├── panorama.py          # Requisitos más pedidos y conclusiones
│   ├── storage.py           # SQLite: perfiles, búsquedas, ofertas y resultados
│   ├── report.py            # Exportación a HTML y CSV
│   ├── secrets.py           # Token de Apify en el llavero
│   ├── sources/
│   │   ├── __init__.py      # SOURCES, plan_search() y run_search()
│   │   ├── apify.py         # Cliente de Apify y sus errores
│   │   ├── base.py          # Source, SearchQuery, normalización de salarios y fechas
│   │   └── infojobs.py, indeed.py, linkedin.py
│   ├── i18n/                # gettext: install(), _() y ngettext(); .mo compilados (no versionados)
│   └── ui/                  # Todo lo que importa GTK
│       ├── gui.py           # Ventana principal, tabla, detalle, Panorama y exportación
│       ├── profile_dialog.py, preferences.py, common.py, theming.py
├── tests/                   # conftest y una prueba por módulo
├── po/                      # grepleo.pot, en.po, README.md
├── debian/                  # changelog, control, copyright, postinst, rules, lanzador, .desktop y manuales
├── build-deb.sh, i18n-extract.sh, i18n-compile.sh
├── .github/workflows/       # ci.yml y cd.yml
├── grepleo.svg, pyproject.toml
├── README.md, README.en.md, CHANGELOG.md, PRIVACY.md, PRIVACY.en.md
└── COPYING, CONTRIBUTING, SECURITY y SUPPORT (.md y .en.md), CODE_OF_CONDUCT.md (bilingüe)
```

Fuera del repositorio, en el equipo: `~/.config/grepleo/settings.json`, `~/.local/share/grepleo/grepleo.db` y el
token en el llavero del sistema.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
