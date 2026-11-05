# Interfaz de usuario

## Ventana principal

De arriba abajo:

1. **Cabecera**: el menú principal (**Preferencias** y **Acerca de Grepleo**) y el menú **Exportar** (informe HTML o
   tabla CSV de lo que se ve ahora).
2. **Perfil** (desplegable con **Nuevo**, **Editar** y **Borrar**) y **búsquedas guardadas** (desplegable con
   **Guardar** y borrar). La entrada «(Búsqueda nueva)» limpia el formulario y la última búsqueda se recupera al abrir.
3. **Formulario de búsqueda**: *Puesto o palabras clave*, ubicación, fecha de publicación (cualquiera, últimas 24
   horas, última semana, último mes), **Solo remoto**, ofertas por fuente, las casillas de las fuentes (cada una con su icono) y el botón **Buscar**. Debajo se muestra el **coste estimado** en Apify.
4. **Pestañas «Ofertas», «Panorama», «Mercado» y «Mapa»**.

## Ofertas

- **Tabla** a la izquierda, con empresa y puesto, ubicación y modalidad, salario, **encaje** (Alto/Medio/Bajo/Sin
  datos, con la puntuación ponderada que ordena la tabla, por ejemplo «62 %»; al pasar el ratón sale el recuento de criterios, por ejemplo `4/6`), estado y el icono de la fuente (su nombre sale al pasar el
  ratón). Las barras de desplazamiento son anchas y siempre visibles. Toda la fila lleva el color del encaje (verde, naranja o rojo) y se ordena por cualquier columna; por
  defecto, de mejor a peor encaje.
- **Filtros**: texto libre (empresa, puesto o requisito), encaje, **ATS** (probable, posible o poco probable), **modalidad** (todas, remoto, híbrido, presencial o sin indicar), tipo y estado (candidatas, todas, favoritas,
  postuladas, descartadas, con notas o recordatorio). El contador muestra «X de Y ofertas».
- **Columna ATS**: la compatibilidad ATS estimada de cada oferta, que se rellena en segundo plano nada más cargar la lista (muestra «…» hasta entonces). Se puede **ordenar** por ella para ver arriba las ofertas donde tu CV más probablemente pasa el filtro, y al pasar el ratón sale el veredicto y la fiabilidad. El editor del perfil avisa si en **Idiomas** escribes un nivel suelto («A2»), que se guardaría como un idioma llamado «A2»: hay que escribir «Inglés A2».
- **Panel lateral** a la derecha, con la oferta elegida. Arriba, siempre a la vista, los botones (**Favorita**,
  **Postulada**, **Descartar** o **Quitar marca**, **Adaptar CV** (abre el terminal con tu IA) y **Abrir oferta** en el navegador). Debajo, un texto que se
  puede seleccionar y copiar, con:
  - el título, la empresa, la ubicación y la modalidad, y una línea con el salario, la experiencia, el contrato, los
    estudios y la fecha;
  - el **encaje** con su color, el tipo de oferta y los avisos de **ficha resumida** o **posiblemente cerrada**
    (el **salario estimado** se marca en la línea de datos);
  - los **criterios** en tres grupos (**habilidades técnicas**, **habilidades blandas** y **condiciones**: experiencia, estudios, salario, modalidad y ubicación), uno por línea, con ✓ / ◐ / ✗ / ? en su color y el motivo (lo que se cumple, en verde; lo que cubres en parte, en naranja; y lo que no, en rojo, también el texto); un requisito que la oferta pide como **imprescindible** y te falta sale con toda la línea resaltada en rojo;
  - la **descripción completa**, sin recortar, dividida en secciones (Requisitos, Se valorará, Ofrecemos…) y
    viñetas, con **lo que pides en tu perfil resaltado en verde** y **lo que prefieres evitar en rojo**.

  Debajo de los botones, el panel tiene **cuatro pestañas** (se recuerda la última que usaste; un punto en «Seguimiento» y «Notas» avisa de que esa oferta tiene algo apuntado):
  - **Oferta**: el texto descrito arriba.
  - **Radar**: los **radares de competencias**, uno bajo otro con scroll. Arriba, el **solape global** y un **minimapa** con una miniatura por radar (el general, primero y algo mayor), con su nombre y su solape, de color verde, naranja o rojo y en gris si la oferta no pide nada de ese tema; al pulsar una miniatura se baja a su radar. Cada radar va en su **tarjeta**, con un borde del color de su solape (el de su miniatura), el título grande y el solape como etiqueta. Después, el **solape global** (cuánto de lo que pide la oferta cubres con tus niveles: más solape, más posibilidades de encaje) y, para cada radar, un polígono con tu perfil relleno (el color se intensifica hacia los extremos) y, superpuesto con trazo discontinuo y el color del encaje, lo que pide la oferta, con su propio porcentaje de solape. El primero es el **general** (técnicas, blandas, experiencia, idiomas y estudios); los siguientes son los **radares por temas** de tu perfil. Un eje que la oferta no permite saber lleva «?». Al pasar el ratón salen los valores. Cada radar lleva una **leyenda lateral** (debajo si el panel es estrecho) que lo explica con palabras: qué es cada polígono, cuántos puntos cubres de los que pide la oferta y, eje por eje, lo que tienes, lo que pide y por qué, si lo cubres (✓ verde) o cuánto te falta (✗ rojo), y lo que más te falta. Arriba del todo, la **compatibilidad ATS estimada** de la oferta: el porcentaje con su barra, el veredicto (probable, posible o poco probable), la fiabilidad, de dónde sale (palabras clave, cargo, estructura del CV y requisitos eliminatorios), las palabras clave que tu CV no cita y qué CV se ha leído. En la pestaña **Oferta** también sale «ATS ≈ X %» junto al encaje.
  - **Seguimiento**: la **fase del proceso** (sin proceso, en proceso, fase final, oferta recibida, contratado, proceso suspendido, rechazado por la empresa o retirado por ti), el **recordatorio** («Recordar el», con calendario y atajos), el cuadro de **próximos pasos** y el **histórico**: cada anotación lleva fecha, tipo (contacto, entrevista, prueba o examen, oferta, otro) y detalle, y se puede editar o borrar. Todo se guarda solo.
  - **Notas**: un cuadro de texto libre para la oferta, que también se guarda solo.
  La columna **Notas** de la tabla muestra un icono si la oferta tiene algo apuntado (notas, fase, próximos pasos,
  histórico o recordatorio), y una alarma si el recordatorio vence hoy o antes. La columna **Estado** muestra debajo la fase del proceso.

  El borde entre la tabla y el panel se arrastra.

## Panorama

Barras con los requisitos más pedidos **solo sobre las ofertas con descripción completa**, y debajo conclusiones
redactadas contando: lo más pedido, lo que conoces y ninguna oferta cita, lo que dominas y pocas ofertas citan, el reparto de encaje, cuántas ofertas son en remoto y
cuántas publican salario. Entre las barras y las conclusiones, dos cuadros calculados en segundo plano: uno rojo degradado, **Qué te falta más veces** (lo que piden tus ofertas y no cubres), y uno verde, **Tus puntos fuertes** (lo que ya tienes y más piden), con una barra y el número de ofertas por elemento. Al final, en un recuadro azul informativo, las conclusiones de la muestra con la primera resaltada; los recuentos (lo más pedido, el encaje, el salario y el remoto) llevan barras de progreso.

## Mercado

Tus radares (el general y los de tema) frente a lo que piden, **de media, las ofertas que ves** (o solo las de encaje alto o medio, o solo las de **encaje bajo**, con el selector de arriba: lo que te falta para llegar a esas ofertas es tu plan de estudio). Arriba, cuánto de lo que piden cubres; después, el minimapa de miniaturas y una tarjeta por radar con su leyenda. La demanda de cada eje es la media **entre las ofertas que lo piden**, y la nota del eje dice en qué porcentaje de ofertas aparece. Ese porcentaje es también el peso del eje en el solape: lo que piden pocas ofertas pesa poco. Debajo, un **desglose por oferta** plegable: una tabla con una fila por oferta (de la que más cubres a la que menos, o como ordenes pulsando una cabecera), con su encaje, el solape global y el solape en cada radar, y la cabecera fija al bajar; pulsar una oferta lleva a ella en la lista. Se calcula en segundo plano al abrir la pestaña (el desglose, al desplegarlo); los filtros se cambian en «Ofertas».

## Plan de estudio

En los huecos del Panorama y en el desplegable **«Plan de estudio»** de Mercado (abierto con el filtro «Solo encaje bajo»), cada habilidad que te falta lleva un botón **«Estudiar»**: sus **certificaciones oficiales** (con enlace a la página del organismo) y **búsquedas del tema en Udemy y Coursera, en español y en inglés**. El plan de Mercado ordena lo que más conviene reforzar: los ejes de tus radares donde lo que piden las ofertas supera tu nivel, por cuántas lo piden y la distancia. No se recomiendan cursos concretos y los enlaces se abren en el navegador.

## Mapa

Las ofertas que ves en la lista, como **puntos sobre un mapa** de OpenStreetMap, claro u oscuro según el tema (en el oscuro las imágenes se invierten y los puntos conservan su color). Cada punto es una ubicación y toma el **color del mejor encaje** de sus ofertas (verde, naranja, rojo o gris si no hay datos); si hay varias, muestra cuántas. La **forma** del punto es la modalidad de la mayoría de sus ofertas (círculo presencial o sin dato, cuadrado redondeado híbrido, anillo remoto) y una leyenda en la esquina lo explica. Al pulsar un punto sale la lista de sus ofertas (la de mejor encaje primero) y al elegir una vuelves a «Ofertas» con ella seleccionada. Arriba, cuántas ofertas están en el mapa, cuántas no tienen ubicación (remoto o sin dato) y el avance de la búsqueda de ubicaciones. Necesita el paquete `gir1.2-shumate-1.0`; sin él, la pestaña dice qué instalar.

## Editor de perfil

Nombre, quién eres, años de experiencia, estudios (Sin indicar, FP, Grado, Máster), idiomas con nivel A1–C2,
salario mínimo bruto anual, **habilidades y niveles** (un botón abre la ventana «Habilidades», ver más abajo), lo que prefieres que no aparezca, modalidades aceptadas,
ubicaciones, tipos de oferta y notas, y una sección **Currículum** (nombre completo, correo, teléfono, **perfiles profesionales** (LinkedIn, GitHub, GitLab, Stack Overflow, web, Behance, Medium y Bluesky, cada uno con su icono y su casilla: basta el nombre de usuario o pegar la dirección, que se limpia sola y avisa si es de otra plataforma) y otros enlaces —uno por línea—, que el CV base junta en una sola línea con su nombre y separados por « · », experiencia profesional, formación y, opcionalmente, un CV que ya tengas). La ventana **«Habilidades y niveles»** (independiente y maximizable) tiene tres zonas: a la izquierda los **grupos** (los radares por temas, «Otras habilidades» y las blandas, con botones para añadir radar, proponer radares desde lo que ya tienes y quitar uno); en el centro las **habilidades del grupo** (cada una con su nombre, sus sinónimos y un deslizador de 0 a 10 con el nivel y su significado, «−1/+1 a todas», añadir una o del catálogo y aviso de repetidas); y a la derecha la **escala de niveles** con la pregunta clave, que resalta la franja del nivel que mueves, y la vista previa del radar del grupo. Los ejes del radar general ya no se fijan a mano: **Técnicas** y **Blandas** se calculan de lo que cubres de lo que cita cada oferta (el eje se corta en 10: «cita 10 o más») y el resto sale de los datos del perfil. La ventana es independiente y se puede **maximizar** (con el botón de su barra de título) o redimensionar; mientras está abierta, la principal queda bloqueada: las cajas de texto crecen con ella y los botones Cancelar y Guardar siempre quedan a la vista. Los detalles están en [Guía de uso](es-01-5-guia-uso).

## Preferencias

Idioma (Sistema, Español, English), tema (Sistema, Claro, Oscuro), token de Apify (con **Comprobar conexión** y
**Olvidar el token**) y gasto máximo por búsqueda. El idioma y el tema se aplican **reiniciando** la aplicación, y
Grepleo lo hace solo al pulsar Aceptar.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
