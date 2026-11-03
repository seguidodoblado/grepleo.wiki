# Especificaciones técnicas

## Pila

- Python 3 con GTK 4 (≥ 4.10) y PyGObject; `keyring` para el token (`python3-keyring`)
- Red con `urllib` de la biblioteca estándar; sin otras dependencias de Python
- Datos en SQLite (`sqlite3`); i18n con `gettext`; licencia GPL-3.0 o posterior
- Identificador de la aplicación: `io.github.seguidodoblado.Grepleo`

## Fuentes de ofertas (Apify)

Cada fuente es un módulo de `sources/` que traduce su entrada y su salida a las del programa. Se ejecutan con la
API *run-sync-get-dataset-items* de Apify y `maxTotalChargeUsd` como parámetro de la URL.

| Fuente | Actor | Descripción | Coste (plan gratuito) |
|---|---|---|---|
| InfoJobs | `igolaizola/infojobs-scraper` | Solo ficha resumida | 0,001 $ + 0,001 $ por oferta |
| Indeed | `valig/indeed-jobs-scraper` | Descripción completa | 0,001 $ + 0,0001 $ por oferta |
| LinkedIn | `valig/linkedin-jobs-scraper` | Descripción completa | 0,001 $ + 0,0004 $ por oferta |

Los tres son **Actors de la comunidad**: pueden cambiar o desaparecer. Los precios son los del plan gratuito de
Apify en el momento de escribir esto. Cada fuente falla de forma independiente y los errores de Apify
(401, 402, 403, 404, 408, 429…) se muestran con un mensaje claro.

## Evaluación (`matching.py`)

Cada criterio da **cumple** (✓), **no cumple** (✗) o **desconocido** (?). Los criterios son: cada requisito
imprescindible y deseable, lo que prefieres evitar, experiencia, salario, modalidad, ubicación, estudios e idiomas.

- Los requisitos se buscan por palabra completa, sin distinguir mayúsculas ni tildes; los sinónimos se separan con `|`.
- La experiencia se lee de textos como «3 años», «de 2 a 4 años», «mínimo 5» o «sin experiencia».
- Los salarios se normalizan a euros brutos anuales.
- Una **ficha resumida** nunca cuenta en contra: lo que no se puede comprobar es «?».
- Pesos: imprescindible 3, deseable 1, evitar 2, experiencia/salario/modalidad/ubicación/idiomas 2, estudios 1.
- **Encaje**: *Alto* si la puntuación es ≥ 0,75 y no falta ningún imprescindible; *Medio* si es ≥ 0,45; *Bajo* en otro caso;
  *Sin datos* si no se pudo comprobar nada.

## Datos locales

- Ajustes: `~/.config/grepleo/settings.json` (idioma, tema y gasto máximo; predeterminado 1 $).
- Base de datos: `~/.local/share/grepleo/grepleo.db` (perfiles, búsquedas, ofertas y resultados).
- El token de Apify va al **llavero del sistema** (servicio `grepleo`), nunca a un fichero.

## Control del gasto

Antes de buscar se estima el coste a partir del número de ofertas por fuente; por encima de 0,25 $ se pide
confirmación. El tope por búsqueda (Preferencias, de 0,1 a 50 $) se reparte entre las fuentes elegidas y, si una estimación lo superaría, **reduce el número de ofertas pedidas** a esa fuente (de 5 a 500 por fuente, 50 por defecto).

## Exportación

El informe HTML es un solo fichero autocontenido, con el texto escapado, solo enlaces `http(s)` y un pequeño filtro.
En el CSV, las celdas que empezarían por `=`, `+`, `-` o `@` se neutralizan contra la inyección de fórmulas.

Ver también: [Estructura de archivos](es-01-6-estructura-archivos).
