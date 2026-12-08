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
│   ├── geocode.py           # De la ubicación escrita de una oferta a un punto (Nominatim, con caché) (sin GTK)
│   ├── study.py             # Plan de estudio: certificaciones oficiales y búsquedas de cursos (sin GTK)
│   ├── market.py            # El mapa del mercado: los radares frente a la demanda media de las ofertas (sin GTK)
│   ├── panorama.py          # Requisitos más pedidos y conclusiones
│   ├── skills.py            # Tus habilidades con nivel y cuánto cubren lo que pide una oferta (sin GTK)
│   ├── skills_edit.py       # Los grupos de la ventana «Habilidades» y la escala de niveles (sin GTK)
│   ├── similar.py           # Herramientas parecidas y términos genéricos para el crédito parcial (sin GTK)
│   ├── gaps.py              # Qué te falta más veces y tus puntos fuertes frente a las ofertas (sin GTK)
│   ├── logsetup.py          # Registro de errores y volcado de hilos con SIGUSR1 (sin GTK)
│   ├── links.py             # Perfiles profesionales: plataformas, limpieza de direcciones y enlaces del CV (sin GTK)
│   ├── ats.py               # Estimación de si el CV pasaría el filtro ATS de una oferta (sin GTK)
│   ├── assistant.py         # Comando y mensaje del asistente de IA y carpeta de trabajo por oferta (sin GTK)
│   ├── cv.py                # El CV base desde el perfil, la oferta como texto y Markdown a HTML (sin GTK)
│   ├── radar.py             # Radares: tu nivel y lo que pide la oferta por ejes, solape y propuestas (sin GTK)
│   ├── incremental.py       # Búsquedas incrementales: ventana de fechas y retirada de ofertas antiguas
│   ├── detail.py            # El texto de una oferta: secciones, viñetas y términos del perfil a resaltar
│   ├── storage.py           # SQLite: perfiles, búsquedas, ofertas y resultados
│   ├── report.py            # Exportación a HTML y CSV
│   ├── secrets.py           # Token de Apify en el llavero
│   ├── assets/              # grepleo.svg, el logotipo
│   ├── sources/
│   │   ├── __init__.py      # SOURCES, plan_search() y run_search()
│   │   ├── apify.py         # Cliente de Apify y sus errores
│   │   ├── base.py          # Source, SearchQuery, normalización de salarios y fechas
│   │   └── infojobs.py, indeed.py, linkedin.py, tecnoempleo.py, michaelpage.py
│   ├── i18n/                # gettext: install(), _() y ngettext(); .mo compilados (no versionados)
│   └── ui/                  # Todo lo que importa GTK
│       ├── gui.py           # Ventana principal, tabla, detalle, Panorama y exportación
│       ├── detail_view.py   # El panel lateral de una oferta (TextView con estilos)
│       ├── assistant_window.py # Terminal embebido con tu CLI de IA y guardado del CV
│       ├── radar_view.py    # El widget de un radar (Cairo)
│       ├── radar_minimap.py # El minimapa: una miniatura por radar con su solape
│       ├── map_page.py      # La pestaña Mapa (libshumate)
│       ├── market_page.py   # La pestaña Mercado
│       ├── radar_panel.py   # La pestaña Radar: un radar por tema y el solape global
│       ├── radar_legend.py  # La leyenda lateral de cada radar y el cuadro ATS
│       ├── study_links.py   # El botón «Estudiar»
│       ├── skills_window.py # La ventana «Habilidades»: grupos, deslizadores y escala de niveles
│       ├── notes_panel.py   # Notas de la oferta, con guardado diferido
│       ├── tracking_panel.py # Fase, próximos pasos, recordatorio e histórico de la oferta
│       ├── date_picker.py   # Selector de fecha con calendario y atajos
│       ├── profile_dialog.py, preferences.py, common.py, theming.py
│       ├── __init__.py
│       └── icons/           # Monogramas de las fuentes e iconos de los perfiles profesionales
├── tests/                   # conftest y una prueba por módulo; test_gui.py lanza las de la interfaz
│   └── gui/                 # Interfaz real: conftest.py, fakes.py y test_flows.py
├── po/                      # grepleo.pot, en.po, README.md
├── docs/                    # screenshot.png (captura del README)
├── debian/                  # changelog, control, copyright, postinst, rules, lanzador, .desktop y manuales
├── build-deb.sh, i18n-extract.sh, i18n-compile.sh
├── packaging/windows/       # PRUEBA-MSYS2.md: guía para probar la viabilidad en Windows (sin instalador)
├── .github/                 # workflows/ (ci.yml y cd.yml) y PULL_REQUEST_TEMPLATE.md
├── pyproject.toml
├── README.md, CHANGELOG.md, PRIVACY.md   # README y PRIVACY, con español e inglés en el mismo fichero
└── COPYING, CONTRIBUTING.md, SECURITY.md, SUPPORT.md, CODE_OF_CONDUCT.md   # los de comunidad también son bilingües, en un solo fichero
```

Fuera del repositorio, en el equipo: `~/.config/grepleo/settings.json`, `~/.local/share/grepleo/grepleo.db` y el
token en el llavero del sistema.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
