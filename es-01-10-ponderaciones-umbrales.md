# Ponderaciones y umbrales

Todos los números que deciden algo en Grepleo, reunidos en un sitio: qué vale cada cosa, de dónde sale el número y
dónde se cambia. La columna **Origen** dice cómo se fijó: **Criterio** (decisión de diseño razonada) o
**Calibrado** (ajustado mirando el reparto sobre ofertas reales).
Para la explicación de cada cálculo, ver [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).

---

## 1. Lo que pide la oferta (`radar.py`)

Es la escala de «demanda» que usan el encaje, la estimación ATS, los radares y los huecos. Para cada elemento
(una tecnología con sus sinónimos) se mira dónde y cómo aparece en la oferta:

| Valor | Constante | Cuándo | Origen |
|---|---|---|---|
| **10** | `DEMAND_REQUIRED` | Está en el título de la oferta, o bajo un encabezado o en una línea con una señal de obligatorio (*imprescindible, indispensable, obligatorio, requisito, requirement, necesario, must, se requiere, mínimo, excluyente, buscamos, qualification*) | Criterio |
| **7** | `DEMAND_NICE` | Aparece bajo una señal de deseable (*valorable, desea, nice to have, plus, bonus, opcional, preferible, se aprecia, ideal, suma*). Lo suave gana a lo duro: «requisitos deseables» es 7 | Criterio |
| **5** | `DEMAND_MENTIONED` | Aparece, pero sin ninguna señal | Criterio |
| **0** | — | No aparece, y la oferta tiene la descripción completa | — |
| **?** | — | No aparece, pero es una ficha resumida: no se puede saber | — |

- La señal de una línea solo cuenta si es una viñeta o tiene menos de 200 caracteres; un encabezado fija la señal de
  todo lo que le sigue.
- En el **encaje**, lo que cita una ficha resumida se toma como un requisito (10): lo que la fuente da en esas fichas
  son los mínimos.

---

## 2. Encaje (`matching.py`)

La puntuación es `Σ (peso × crédito) / Σ peso`, sobre los criterios que se pueden decidir (los «?» no cuentan).

### Pesos de cada criterio

| Criterio | Peso | Constante | Origen |
|---|---|---|---|
| Tecnología pedida como requisito (10) | 3 | `W_REQUIRED` | Criterio |
| Tecnología pedida como deseable (7) | 2 | `W_NICE_ASK` | Criterio |
| Tecnología solo mencionada (5) | 1 | `W_MENTIONED` | Criterio |
| Habilidad blanda pedida | 1 | `W_SOFT` | Criterio |
| Algo que prefieres evitar y aparece | 2 | `W_AVOID` | Criterio |
| Experiencia | 3 | `W_EXPERIENCE` | Criterio |
| Nivel del puesto (cuando no dice los años) | 3 | `W_EXPERIENCE` | Criterio |
| Salario · modalidad · ubicación | 2 cada uno | `W_SALARY`, `W_WORK_MODE`, `W_LOCATION` | Criterio |
| Idiomas (uno por idioma pedido) | 2 | `W_LANGUAGE` | Criterio |
| Estudios | 1 | `W_STUDIES` | Criterio |

### Crédito: cuánto cubres de cada criterio (de 0 a 1)

| Caso | Crédito | Constante | Origen |
|---|---|---|---|
| Tienes la habilidad | `mín(tu nivel, lo que pide) / lo que pide`; **desde 0,8 se da por cubierto del todo (1)** | `FULL_CREDIT` = 0,8 | Criterio |
| Tu nivel de una habilidad de tus listas | su **propio nivel** (0 a 10), que pones en la ventana «Habilidades»; sin nivel, 10 si la dominabas y 7 si la conocías | `Profile.skill_levels` | Criterio |
| Una habilidad blanda pedida | `mín(tu nivel, 7) / 7`; desde 0,8 (nivel 6) cubierta del todo | `SOFT_DEMAND` = 7 | Criterio |
| Tu nivel de un elemento de un radar por tema | el nivel de ese eje (manda sobre lo anterior) | — | Criterio |
| Tienes la plataforma o la base de lo que piden (AWS para EC2, Git para GitHub…) | el crédito de la base × **0,9** | `PARENT_FACTOR` = 0,9 | Criterio |
| Tienes algo parecido (otra nube, otro CI/CD…) | el crédito de lo parecido × **0,6** | `SIMILAR_FACTOR` = 0,6 | Criterio |
| Piden un término genérico («Cloud», «IaC», «CI/CD») | lo cubre cualquiera de sus concreciones, con el nivel de esa; «CI» y «CD» por separado cubren «CI/CD» | `UMBRELLAS` | Criterio |
| No lo tienes | 0 | — | — |
| Experiencia: te falta **1 año** | **0,6** | `EXPERIENCE_CREDIT` | Criterio |
| Experiencia: te faltan **2 años** | **0,3** | `EXPERIENCE_CREDIT` | Criterio |
| Experiencia: te faltan **3 o más** | 0 | — | Criterio |
| Nivel del puesto: el título dice «Senior», «Lead»… | se suponen **5 años** (`SENIOR_YEARS`) y se aplica el mismo crédito de experiencia | `SENIOR_YEARS` = 5 | Criterio |
| Nivel del puesto: el título dice «Junior», «Trainee»… | 1 | — | Criterio |

Los grupos de herramientas parecidas, de plataformas con sus servicios y de términos genéricos están en `similar.py`
(`SIMILAR_GROUPS`, `PARENTS`, `UMBRELLAS`).

### Tramos del encaje

| Tramo | Puntuación | Constante | Origen |
|---|---|---|---|
| **Alto** | ≥ 0,80 | `HIGH_SCORE` | Calibrado |
| **Medio** | ≥ 0,55 | `MEDIUM_SCORE` | Calibrado |
| **Bajo** | el resto | — | — |
| **Sin datos** | no se pudo decidir ningún criterio | — | — |

- **Evidencia mínima** (`EVIDENCE` = 6, Criterio): si lo que la oferta pide en habilidades pesa menos de 6, la
  diferencia se suma al denominador como no cubierta. Así una oferta que casi no concreta nada no es Alto solo por sus
  condiciones (modalidad, ubicación…).
- **Calibrado** significa que, con 232 ofertas reales, estos valores dieron un reparto de unas **19 % Alto, 55 % Medio
  y 25 % Bajo**.
- Un hueco **resta pero no fija** el encaje: ya no hay un tope por faltar un requisito.

---

## 3. Estimación ATS (`ats.py`)

| Parte | Peso | Cómo se mide | Constante |
|---|---|---|---|
| Palabras clave | **60 %** | Las palabras clave de la oferta que tu CV cita, ponderadas por lo que las pide (10, 7 o 5) | `W_KEYWORDS` |
| Cargo | **15 %** | Qué parte de las palabras del título de la oferta aparece en tu CV (por raíz) | `W_TITLE` |
| Estructura | **25 %** | `(resumen o años + 2 × experiencia + formación + idiomas + habilidades) / 6` | `W_FORMAT` |

Origen del reparto 60/15/25: Criterio. Si una parte no se puede medir, el resto se reparte entre las que sí.

### Descuentos por requisitos eliminatorios (se multiplican)

| Caso | Factor | Constante | Origen |
|---|---|---|---|
| Experiencia: te falta hasta **1 año** | × 0,85 | `EXPERIENCE_FACTORS` | Criterio |
| Experiencia: te faltan **2 años** | × 0,70 | `EXPERIENCE_FACTORS` | Criterio |
| Experiencia: te faltan **3 o más** | × 0,60 | `KNOCKOUT_FACTOR` | Criterio |
| Estudios o idioma que no cumples (cada uno) | × 0,60 | `KNOCKOUT_FACTOR` | Criterio |

### Tramos, fiabilidad y tope

| Qué | Valor | Constante |
|---|---|---|
| **Probable** que pase el filtro | ≥ 70 % | `LIKELY` |
| **Posible** | ≥ 45 % | `POSSIBLE` |
| **Poco probable** | < 45 % | — |
| Fiabilidad **alta** | descripción completa y **4 o más** palabras clave reconocidas | — |
| Fiabilidad **media** | descripción completa con menos | — |
| Fiabilidad **baja** | ficha resumida, o ninguna palabra clave técnica | — |
| **Tope** | una oferta completa sin ninguna palabra clave técnica no pasa del **44 %** (`POSSIBLE − 1`) | — |

---

## 4. Radares (`radar.py`, `ui/radar_minimap.py`)

### Radar general: qué mide cada lado de cada eje (todos de 0 a 10)

| Eje | Lo que pide la oferta | Tu lado |
|---|---|---|
| Técnicas | cuántas tecnologías cita (**tope 10**) | lo que cubres de ellas (con el crédito del encaje), a la altura de lo que pide |
| Blandas | **2 ×** las habilidades blandas que cita (tope 10) | lo que cubres de ellas, a la altura de lo que pide |
| Experiencia | los años que pide (tope 10) | tus años |
| Idiomas | el nivel más alto que pide × 10/6 (un idioma sin nivel cuenta como B1) | tu mejor nivel × 10/6 |
| Estudios | FP 1, grado 2, máster 3, × 10/3 (0 si la oferta completa no pide estudios) | tu nivel × 10/3 |

Ya no hay deslizadores: tu lado sale de tus habilidades y de los datos del perfil. Todo esto es **Criterio**.

### Radares por tema

| Qué | Valor | Constante |
|---|---|---|
| Elementos por radar | de **3 a 8** | `MIN_AXES`, `MAX_AXES` |
| Nivel de un elemento nuevo | 5 | `DEFAULT_LEVEL` |
| Solape de un radar | `Σ mín(tu nivel, lo que pide) / Σ lo que pide`, solo en los ejes que la oferta pide | — |
| Solape global | la misma cuenta con todos los radares juntos | — |
| Radio mínimo al dibujar | 1,2 (para que un 0 o un «?» no colapse el polígono) | `MIN_DRAWN` |
| Leyenda: un eje está cubierto | tu nivel ≥ lo que pide; la falta es la diferencia; se listan las 3 mayores | — |

### Minimapa (`ui/radar_minimap.py`)

| Color de la miniatura | Solape | Constante |
|---|---|---|
| Verde | ≥ 75 % | `HIGH` |
| Naranja | ≥ 45 % | `MEDIUM` |
| Rojo | < 45 % | — |
| Gris atenuado | la oferta no pide nada de ese tema | — |

> **Ojo:** estos umbrales (75 % y 45 %) son distintos de los del encaje (80 % y 55 %). Son medidas diferentes: el
> solape es cuánto cubres de un radar y el encaje es la puntuación global de la oferta.

---

### Mercado (`market.py`)

| Qué | Valor |
|---|---|
| Demanda de un eje | la **media entre las ofertas que lo piden** (con la misma escala de 5, 7 y 10) |
| Peso de un eje en el solape | la **parte de las ofertas que lo piden** (0 a 1): lo que piden pocas ofertas pesa poco |
| Solape | `Σ mín(tu nivel, demanda) × peso / Σ demanda × peso` |
| Ofertas que cuentan | solo las de descripción completa, de las que ves, solo las de encaje alto o medio o solo las de encaje bajo |
| Colores | los del minimapa (75 % y 45 %) |

---

## 5. Panorama, huecos y puntos fuertes (`gaps.py`, `panorama.py`)

| Qué | Valor | Constante |
|---|---|---|
| Hueco: una oferta que lo pide y el crédito del encaje no llega a «cubierto del todo» | la misma cuenta del encaje (0,8; ver el apartado 2), sin umbral propio | `FULL_CREDIT` |
| Punto fuerte: un eje de radar con nivel de | **7** o más | `LOW_LEVEL` (`gaps.py`) |
| Filas de «Qué te falta más veces» | 12 | `limit` de `find_gaps` |
| Filas de «Tus puntos fuertes» | 8 | `limit` de `find_strengths` |
| Orden de ambos | 1º las ofertas de encaje alto o medio que lo piden, 2º las que lo piden como requisito, 3º el total | — |
| Punto fuerte | eje de radar con nivel de 7 o más, o una habilidad de «Lo que dominas» o «Lo que conoces» | — |
| Barras de requisitos | las 20 más citadas | — |
| Conclusión «Lo que dominas y pocas ofertas citan» | lo que dominas y aparece en menos del **20 %** de las ofertas con detalle; se nombran las 6 menos citadas | `RARE_LISTED` (`panorama.py`) |

---

## 6. Otros números

| Qué | Valor | Dónde |
|---|---|---|
| Cálculo del ATS de la tabla | por tandas de **12** ofertas | `ATS_CHUNK` (`ui/gui.py`) |
| Filtro ATS | probable ≥ 70 · posible 45–70 · poco probable < 45 | `ATS_FILTERS` (`ui/gui.py`) |
| Confirmar una búsqueda | si el coste estimado pasa de **0,25 $** | `CONFIRM_ABOVE_USD` (`ui/gui.py`) |
| «Solo novedades» | cubre hasta 22 h (24 h), 6 días (semana) o 13 días (mes); pasado eso, no se pide solo lo nuevo | `_WINDOWS` (`incremental.py`) |
| Ofertas viejas | las publicadas hace más de **60 días** se retiran, salvo las que tienen estado o seguimiento | `STALE_DAYS` (`incremental.py`) |
| Michael Page | 30 ofertas por página, 4 páginas como máximo, 0,4 s entre peticiones, 3 fichas a la vez; una descripción de menos de 150 caracteres es un resumen | `sources/michaelpage.py` |
| Texto de la oferta aplastado en una línea | se trocea si la línea supera **300** caracteres; las palabras pegadas solo se tratan como lista si hay más de **3** cortes | `_FLAT_LINE`, `_MIN_LIST_BREAKS` (`detail.py`) |

---

## Cómo cambiar un número

1. Busca la constante en la tabla y en su archivo.
2. Cambia el valor y ejecuta las pruebas (`pytest`): varias comprueban el reparto de los tramos.
3. Si es del encaje, compáralo antes y después con una copia de tus ofertas, como se hizo con el reparto 19/55/25.
