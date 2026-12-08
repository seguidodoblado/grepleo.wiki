# Historial de versiones

El detalle completo está en el [`CHANGELOG.md`](https://github.com/seguidodoblado/grepleo/blob/main/CHANGELOG.md) del repositorio.

## 0.1.1 (2026-12-08)

- Corregidas las tildes que quedaban flotando en los campos de texto con IBus y GTK 4.
- Pruebas automáticas de la interfaz, con su propio trabajo en el CI.
- Cálculos repetidos (encaje, radares, huecos y ATS) guardados en memoria para ir más rápido.
- El logotipo pasa a `src/grepleo/assets/`.
- Documentos del repositorio en un único fichero con español e inglés, y nueva cláusula de licencia para las contribuciones.

## 0.1.0 (2026-11-05)

Primera versión:

- Búsqueda en InfoJobs, Indeed, LinkedIn y Tecnoempleo con Actors de Apify y en Michael Page leída directamente de su web, con las ofertas repetidas unificadas y las búsquedas incrementales («solo novedades»).
- Perfiles con **habilidades de nivel propio** (ventana «Habilidades» con la escala de niveles) y evaluación con reglas locales sobre lo que pide cada oferta, con crédito parcial por nivel y por herramientas parecidas (✓, ◐, ✗, ?, encaje Alto, Medio o Bajo).
- Radares de competencias por oferta (el general y los de tema, con minimapa y leyenda), estimación de compatibilidad ATS y asistente de CV con tu propia IA.
- Seguimiento por oferta (fase, próximos pasos, histórico, recordatorio y notas) y texto de la oferta formateado.
- Panorama (con «Qué te falta más veces», «Tus puntos fuertes» y barras), **Mercado** (con plan de estudio) y **Mapa** de OpenStreetMap con el color del encaje.
- Búsquedas guardadas, estado por oferta y base de datos local, con migración automática de perfiles.
- Exportación a informe HTML y a CSV.
- Control del gasto en Apify y token en el llavero del sistema.
- Español e inglés con selector de idioma, tema Sistema/Claro/Oscuro, paquete `.deb`, CI y CD.

## Previsto

- Evaluación con IA como segundo módulo, para entender frases y contexto además de palabras.
