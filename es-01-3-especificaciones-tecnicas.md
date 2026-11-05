# Especificaciones técnicas

## Pila

- Python 3 con GTK 4 (≥ 4.10) y PyGObject; `keyring` para el token (`python3-keyring`)
- Red con `urllib` de la biblioteca estándar; sin otras dependencias de Python
- Datos en SQLite (`sqlite3`); i18n con `gettext`; licencia PolyForm Noncommercial 1.0.0
- Identificador de la aplicación: `io.github.seguidodoblado.Grepleo`

## Fuentes de ofertas (Apify)

Cada fuente es un módulo de `sources/` que traduce su entrada y su salida a las del programa. Se ejecutan con la
API *run-sync-get-dataset-items* de Apify y `maxTotalChargeUsd` como parámetro de la URL.

| Fuente | Actor | Descripción | Coste (plan gratuito) |
|---|---|---|---|
| InfoJobs | `unfenced-group/infojobs-net-scraper` | Descripción completa (`fetchDetails`), salario desglosado y modalidad | 0,00005 $ + 0,00079 $ por oferta |
| Indeed | `valig/indeed-jobs-scraper` | Descripción completa | 0,001 $ + 0,0001 $ por oferta |
| LinkedIn | `valig/linkedin-jobs-scraper` | Descripción completa | 0,001 $ + 0,0004 $ por oferta |
| Tecnoempleo | `blackfalcondata/tecnoempleo-scraper` | Descripción completa, salario desglosado y tecnologías | 0,01 $ + 0,0015 $ por oferta |
| Michael Page | *(sin Actor: lectura directa de `michaelpage.es`)* | Descripción completa y sector; el salario solo como banda mínima | Gratis |

InfoJobs no tiene filtro de «solo remoto» en su Actor: se aplica en local sobre lo que devuelve (`Source.refine`). Los cuatro primeros son **Actors de la comunidad**: pueden cambiar o desaparecer. Los precios son los del plan gratuito de
Apify en el momento de escribir esto. Cada fuente falla de forma independiente y los errores de Apify
(401, 402, 403, 404, 408, 429…) se muestran con un mensaje claro.

**Michael Page es una fuente local** (`sources/michaelpage.py`): lee su web pública desde el equipo con `urllib`, sin Apify,
sin token y sin coste. Pide las páginas de resultados (`/jobs?search=…&page=N`, 30 ofertas por página, hasta 4 páginas) y la
ficha de cada oferta (JSON-LD `JobPosting`, con 3 peticiones a la vez y 0,4 s de pausa), solo en rutas que su `robots.txt`
permite, y se identifica con `Grepleo/<versión>`. La web exige todas las palabras a la vez y responde 404 si no hay ofertas: un 404 se trata como «sin resultados» y una lista separada por comas se busca término a término. La web no filtra por ciudad con texto libre, así que la ubicación se filtra
en local (conservando las ofertas remotas). El salario es la banda mínima del portal (40, 60, 80 mil…): se muestra como
«desde X €» y no puntúa el criterio de salario. Si falla la lista, el error se muestra; si falla una ficha, se conserva el
resumen marcado como ficha resumida.

> Todos los pesos, créditos y umbrales, con su origen y dónde cambiarlos, están en [Ponderaciones y umbrales](es-01-10-ponderaciones-umbrales).

## Evaluación (`matching.py`)

Cada criterio da **cumple** (✓), **parcial** (◐), **no cumple** (✗) o **desconocido** (?). Los criterios son lo que
**pide la oferta**: cada tecnología del catálogo de requisitos (más lo de tu perfil y tus radares) que cita, las habilidades
blandas que cita, lo que prefieres evitar, experiencia, nivel del puesto, salario, modalidad, ubicación, estudios e idiomas.
Lo que tienes y la oferta no cita no cuenta.

- Los requisitos se buscan por palabra completa, sin distinguir mayúsculas ni tildes; los sinónimos se separan con `|`.
- La experiencia se lee de textos como «3 años», «de 2 a 4 años», «mínimo 5» o «sin experiencia».
- Los salarios se normalizan a euros brutos anuales.
- Una **ficha resumida** nunca cuenta en contra: lo que no se puede comprobar es «?».
- Lo que tienes (`_my_skills`): los ejes de tus radares y tus habilidades de las listas, cada una con su **propio nivel** de 0 a 10 (`Profile.skill_levels`; sin nivel, lo que dominabas cuenta 10 y lo que conocías 7), con el del radar por delante si está en uno. El crédito de una habilidad pedida es `min(nivel, lo que pide) / lo que pide` (≥ 0,8 cuenta como cubierto); si no la tienes pero sí algo parecido (`similar.py`, grupos de herramientas), 0,6 del crédito de lo parecido; un término genérico («Cloud», «IaC», «CI/CD») lo cubre cualquiera de sus concreciones, «CI» más «CD» cubren «CI/CD», y tener la plataforma o la base cubre 0,9 de lo que se pide de ella (AWS para EC2, S3 o EKS; Git para GitHub; SQL para PostgreSQL).
- Pesos: habilidad pedida como requisito (o en el título) 3, como deseable 2, solo mencionada 1; blanda 1; evitar 2; experiencia 3 (si faltan 1 o 2 años cubre 0,6 o 0,3); nivel del puesto 3; salario/modalidad/ubicación/idiomas 2; estudios 1.
- **Encaje**: la puntuación es la suma de peso × crédito entre la suma de pesos; *Alto* ≥ 0,80, *Medio* ≥ 0,55, *Bajo* en otro caso, *Sin datos* si no se pudo comprobar nada. Un hueco resta pero no fija el encaje. Si lo pedido en habilidades pesa menos de 6, la diferencia cuenta como no cubierta, para que una oferta que no concreta nada no sea Alto solo por sus condiciones.

## Radares de competencias (`radar.py`, `ui/radar_view.py`, `ui/radar_panel.py`, `ui/skills_window.py`)

Cada radar compara dos polígonos con la misma escala de 0 a 10: **tu nivel** y **lo que pide la oferta**. El **solape** de un radar es la suma de `min(tu nivel, lo que pide)` entre la suma de lo que pide, contando solo los ejes que la oferta pide y se pueden saber; el **solape global** hace la misma cuenta con todos los radares juntos.

- **Radar general** (`general_radar`): cinco ejes. De la oferta: cuántas tecnologías cita (`asked_specs`, cada una una vez, con tope 10), dos por cada habilidad blanda que cita, los años que pide, el mayor nivel de idioma y los estudios. Tu lado: en **técnicas y blandas**, lo que cubres de lo que cita (`coverage_shares`, con el crédito parcial del encaje) a la misma altura que lo que pide (cita 15 y cubres el 60 % marca lo mismo que cita 10 y cubres el 60 %); experiencia = tus años; idiomas = tu mejor nivel MCER; estudios = FP 3,3, grado 6,7 y máster 10. Ya no hay deslizadores del radar general.
- **Radares por temas** (`Profile.radars`, `topic_radar`): los define el perfil, de 3 a 8 elementos cada uno. Cada elemento es un término con sinónimos y tu nivel (`AWS|amazon web services = 8`). Lo que pide la oferta de un elemento (`term_demand`) sale de su texto estructurado en secciones: **10** si lo cita como requisito o en el título, **7** si lo cita como deseable (bajo «Se valorará», «Deseables», «Nice to have»… o con una marca como «deseable» o «plus» en la misma línea), **5** si solo lo menciona, **0** si no aparece y **«?»** si la ficha es resumida y no lo cita.
- **Proponer** (`suggest_radars`): agrupa las habilidades técnicas del perfil en Cloud, Lenguajes, Datos, Metodologías y herramientas, y Sistemas y redes (los temas con menos de tres elementos se juntan en «Otras habilidades»), y las blandas aparte; los imprescindibles empiezan en 7 y los deseables en 5.
- Se dibujan con Cairo (`python3-gi-cairo`): anillos y ejes, tu polígono con un degradado radial que se intensifica hacia los extremos y el de la oferta encima, discontinuo y con el color de su encaje. Un valor 0 o «?» se dibuja con un radio mínimo (`drawn_value`) para que el radar sea siempre un polígono completo y no se colapse a una línea; el valor real sigue en el tooltip y en el solape, y un eje sin dato lleva un círculo hueco y «?» en la etiqueta.

## Mercado (`market.py`, `ui/market_page.py`)

Los radares del perfil frente a la demanda **media** de las ofertas que se ven (todas, solo las de encaje alto o medio, o solo las de encaje bajo). La demanda de un eje es la media entre las ofertas que lo piden y su peso en el solape es la parte de ofertas que lo piden (`RadarData.weights`); en técnicas y blandas, tu lado es lo que cubres de lo que cita cada oferta. Se calcula en un hilo al abrir la pestaña, con un testigo para descartar resultados viejos y una clave que evita recalcular si nada cambió. Detalle en [Ponderaciones y umbrales](es-01-10-ponderaciones-umbrales).

## Plan de estudio (`study.py`, `ui/study_links.py`)

`study_plan(market)` ordena los ejes de los radares por tema donde la demanda media supera tu nivel por `parte de ofertas que lo piden × (demanda − nivel)`. `certifications_for(nombre)` busca en una tabla propia (`CERTIFICATIONS`, con `LAST_REVIEW`) las certificaciones del tema o, si es un servicio de una plataforma, las de esta (`similar.parents_of`); `course_links(nombre)` construye las búsquedas de Udemy (`lang=es|en`) y Coursera (`language=Spanish|English`). La aplicación no consulta esos sitios: el botón «Estudiar» solo abre las direcciones en el navegador.

## Mapa (`geocode.py`, `ui/map_page.py`)

Las ofertas visibles como marcadores de libshumate (`gir1.2-shumate-1.0`, opcional con aviso) sobre las imágenes de OpenStreetMap (sin clave); en el tema oscuro el mapa se invierte con un filtro CSS y cada marcador se invierte otra vez para conservar su color. Cada marcador es un lugar, con el color del mejor encaje de sus ofertas. `clean_place()` descarta lo remoto o sin lugar y limpia el texto; `Geocoder` pregunta a **Nominatim** (una petición por segundo, agente `Grepleo/x.y.z`) en un hilo, y los resultados —también los «no encontrado»— se guardan en la tabla `geocache`; un fallo de red para el lote y no se guarda.

## Compatibilidad ATS estimada (`ats.py`)

Un ATS (*applicant tracking system*) es el programa con el que muchas empresas criban los CV antes de que los lea una persona. **No existe un porcentaje de éxito publicado**: cada empresa configura el suyo. Grepleo calcula en local una **estimación explicable** con lo que esos filtros suelen mirar:

| Parte | Peso | Cómo se mide |
|---|---|---|
| Palabras clave | 60 % | Las palabras clave de la oferta (catálogo, habilidades blandas y requisitos de tu perfil que la oferta cita) que tu CV también cita, ponderadas por cuánto las pide la oferta: requisito o título 10, deseable 7, solo mencionada 5 (`term_demand`). Con ficha resumida no se calcula |
| Cargo | 15 % | Qué parte de las palabras del título de la oferta aparecen en tu CV, comparadas por raíz («ingeniero», «ingeniera») |
| Estructura | 25 % | Cuántas secciones estándar tiene tu CV con contenido (resumen, experiencia —cuenta doble—, formación, idiomas y habilidades) |

Después, cada **requisito eliminatorio** que no cumples (`knockout_criteria`) multiplica el resultado: la **experiencia** según los años que te faltan (hasta 1 año, ×0,85; 2 años, ×0,7; 3 o más, ×0,6, porque las ofertas de «2 años» suelen aceptar 1 y a partir de 3 el filtro suele descartar de verdad), y los **estudios** (si los indicas) y los **idiomas**, ×0,6 cada uno. Si la oferta es completa pero no cita **ninguna palabra clave técnica** conocida (las blandas no cuentan, porque las cita cualquier oferta), no es de tu campo o usa un vocabulario que el catálogo no tiene: la parte de palabras clave no se puede medir y el resultado **no pasa del 44 %**, con fiabilidad baja; sin esto, la estructura del CV dejaría en lo más alto puestos que no tienen nada que ver. El veredicto es *probable* desde el 70 %, *posible* desde el 45 % y *poco probable* por debajo. La **fiabilidad** es alta con descripción completa y cuatro o más palabras clave, media con descripción completa y pocas, y baja con ficha resumida. El cálculo cuesta unos 12 ms por oferta y se hace en segundo plano, por tandas de 12, para rellenar la columna **ATS** de la tabla sin bloquear la ventana; se guarda por oferta y huella del perfil, y se rehace si el perfil cambia.

El texto que se lee de tu CV es el CV base construido desde el perfil más, si lo subiste, el texto de tu CV (texto plano, Markdown, Word y OpenDocument; un PDF no se lee). Se muestra en la pestaña Radar con las palabras clave que tu CV no cita, y el porcentaje y esas palabras se pasan también al asistente de IA en `oferta.md`. Todo es local: no se envía nada a ningún sitio.

## Asistente de IA para el CV (`assistant.py`, `cv.py`, `ui/assistant_window.py`)

No usa ninguna API ni Apify: abre en un terminal embebido (VTE) **tu propia CLI de IA** con tu sesión, como el asistente de Comic Identify.

- **Comando:** una plantilla con `{prompt}` (`claude {prompt}` por defecto, también `codex {prompt}` u `opencode --prompt {prompt}`), que se trocea con `shlex` y se lanza desde tu shell interactiva (`$SHELL -ic exec …`) para que encuentre CLIs que solo están en el `PATH` de tu `~/.bashrc`. Se guarda en `settings.json` (`assistant`).
- **Mensaje:** editable en Preferencias (`assistant_prompt`; el de serie no se congela). Admite `{offer}`, `{cv}`, `{upload}` y `{output}`: pide adaptar el CV a la oferta sin inventar nada, en una columna y con secciones estándar para ATS, y escribir `cv-adaptado.md`.
- **Carpeta de trabajo por oferta** (`~/.local/share/grepleo/cv/<oferta>/`): `oferta.md` (descripción y cómo encaja tu perfil, con los criterios ✓/✗/?), `cv-base.md` (el CV construido desde el perfil: resumen, experiencia, formación, idiomas y habilidades), `cv-subido.<ext>` (copia del CV que hayas elegido) y el resultado. La sesión no ve tus proyectos. El resultado anterior se aparta como `cv-adaptado-<fecha>.md`.
- **Resultado:** la ventana comprueba si existe `cv-adaptado.md` y ofrece **Guardar CV como…** (Markdown tal cual o HTML autocontenido e imprimible con `markdown_to_html`, con todo el texto escapado) y **Abrir carpeta**.
- Al cerrar la ventana con la CLI viva, la ventana **se oculta y no se destruye** hasta que la CLI ha terminado (o pasan 8 s): la CLI recibe SIGHUP ya y, si lo ignora, SIGTERM a los 1,5 s y SIGKILL a los 4 s, solo si sigue siendo el líder de la sesión que lanzó el terminal. Destruir el terminal con su proceso vivo dejaba que el aviso «child-exited» llegara a un objeto ya liberado y la aplicación se caía (*segmentation fault*). Al cerrar la aplicación, `AssistantWindow.shutdown()` termina la CLI de inmediato (sin esperar al bucle de eventos).
- Requiere `gir1.2-vte-3.91` (recomendado en el paquete); sin él, el botón avisa de qué instalar.

## Datos locales

- Ajustes: `~/.config/grepleo/settings.json` (idioma, tema, gasto máximo —predeterminado 1 $— y la pestaña del panel de la oferta).
- Base de datos: `~/.local/share/grepleo/grepleo.db` (perfiles, búsquedas, ofertas, resultados y el seguimiento de cada oferta: notas, recordatorio, fase, próximos pasos e histórico en la tabla `events`, y las ubicaciones ya buscadas para el mapa en `geocache`). Al abrir una base anterior a los niveles por habilidad, se deja una copia (`grepleo.db.antes-de-niveles`) y los perfiles se migran.
- El token de Apify va al **llavero del sistema** (servicio `grepleo`), nunca a un fichero.

## Control del gasto

Antes de buscar se estima el coste a partir del número de ofertas por fuente; por encima de 0,25 $ se pide
confirmación. El tope por búsqueda (Preferencias, de 0,1 a 50 $) se reparte entre las fuentes elegidas y, si una estimación lo superaría, **reduce el número de ofertas pedidas** a esa fuente (de 5 a 500 por fuente, 50 por defecto).

## Búsquedas incrementales

`incremental.py` decide si una búsqueda repetida puede pedir solo novedades: la consulta tiene que ser la misma
(palabras, ubicación y «Solo remoto», sin distinguir mayúsculas ni tildes), las fuentes elegidas tienen que estar entre
las de la búsqueda anterior y la «Última búsqueda» debe tener fecha. La ventana de fechas es la más corta que cubre
el tiempo transcurrido, con margen: «día» hasta 22 horas, «semana» hasta 6 días y «mes» hasta 13 (que son 14 o 15
días en InfoJobs e Indeed); pasado eso no se garantiza la cobertura y se hace una búsqueda completa. Las ofertas nuevas
se unen a las guardadas (`merge_jobs` prefiere la que trae la descripción completa) y las de más de 60 días se
retiran, salvo favoritas y postuladas. El coste máximo estimado no cambia, porque no se sabe cuántas habrá, pero
los Actors cobran por oferta devuelta.

## Exportación

El informe HTML es un solo fichero autocontenido, con el texto escapado, solo enlaces `http(s)` y un pequeño filtro.
En el CSV, las celdas que empezarían por `=`, `+`, `-` o `@` se neutralizan contra la inyección de fórmulas.

Ver también: [Estructura de archivos](es-01-6-estructura-archivos).
