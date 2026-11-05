# Descripción del producto

**Grepleo** es una aplicación de escritorio para Debian y derivados (GTK 4 + PyGObject) que busca ofertas de
empleo en **InfoJobs, Indeed, LinkedIn, Tecnoempleo y Michael Page** y comprueba, oferta por oferta, **qué criterios de tu perfil cumples**.

## Qué problema resuelve

Buscar el mismo puesto en tres portales da listas largas y repetidas, y cada oferta hay que leerla entera para saber
si encaja. Grepleo lanza la búsqueda una sola vez, une las ofertas repetidas y te dice, por cada una, qué cumples
(✓), qué no (✗) y qué no se puede saber (?).

## Qué hace

- **Búsqueda a la vez en cuatro fuentes**: puesto o palabras clave, ubicación, fecha de publicación y solo remoto.
  Las ofertas se obtienen con *Actors* de la comunidad de [Apify](https://apify.com/) y las repetidas entre
  portales se unifican.
- **Evaluación con reglas locales** frente a tu perfil: lo que pide cada oferta frente a lo que dominas (con sinónimos y crédito por herramientas parecidas),
  experiencia, estudios, idiomas con nivel, salario mínimo, modalidad, ubicación y lo que prefieres no encontrar.
  Resultado: un encaje **Alto, Medio, Bajo o Sin datos**.
- **Honestidad con lo que falta**: una ficha resumida no trae la descripción completa; lo que no se puede
  comprobar queda como «?» y no cuenta en tu contra.
- **Varios perfiles** y **búsquedas guardadas**; marcas cada oferta como favorita, postulada o descartada.
- **Panorama**: qué requisitos se repiten en la muestra y conclusiones calculadas contando.
- **Exportación** a informe HTML autocontenido o a tabla CSV.
- **Control del gasto** en Apify: estimación antes de buscar, confirmación si es alta y tope por búsqueda.

## Qué no hace

- No entiende frases ni contexto: la evaluación es por palabras y sinónimos. Una evaluación con IA está prevista
  para una versión futura.
- No se postula por ti ni envía nada a los portales.
- No tiene servidor, cuenta ni sincronización: todo vive en tu equipo.

## Para quién es

Para quien busca empleo de un puesto concreto y quiere comparar muchas ofertas con sus propios criterios. Es un
proyecto personal con el código público, licenciado bajo GPL-3.0 o posterior.

Ver también: [Interfaz de usuario](es-01-2-interfaz-usuario), [Guía de uso](es-01-5-guia-uso).
