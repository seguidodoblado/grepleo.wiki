# Guía de uso

## Primera vez

1. Guarda tu token de Apify en **Preferencias** (ver [Instalación y configuración](es-01-4-instalacion-configuracion)).
2. Crea tu perfil con **Nuevo** junto al desplegable *Perfil*.
3. Escribe el puesto en *Puesto o palabras clave*, elige ubicación y fuentes, y pulsa **Buscar**.

## Crear un perfil

- **Habilidades y niveles**: el botón «Editar habilidades y niveles…» abre una ventana (que se puede maximizar) donde cada habilidad tiene su **nombre**, sus **sinónimos** (separados por comas) y un **deslizador de 0 a 10**. A la derecha, la **escala de niveles** siempre a la vista, que resalta la franja del que mueves: la pregunta clave es «¿me presentaría a una oferta que lo pide como requisito y lo defendería en la entrevista?» (7 cubre del todo lo que se pide como «se valora», 8 cubre un requisito). A la izquierda, los **grupos**: los radares por temas (Cloud, Lenguajes…, de 3 a 8 habilidades), «Otras habilidades» y las blandas; puedes añadir radares, proponer radares desde lo que ya tienes, quitar uno, subir o bajar un punto todas las del grupo y añadir habilidades del catálogo de tecnologías habituales. Las **habilidades blandas** tienen su propia escala (práctica y ejemplos, no herramientas), que sustituye a la de las técnicas al elegir su grupo: con 6 o más cubren del todo lo que pide una oferta. Avisa si una habilidad está en dos grupos.
- **Prefiero que no aparezcan**: lo que restaría (por ejemplo `guardias`).
- **Años de experiencia**, **estudios** (Sin indicar, FP, Grado, Máster) e **idiomas** con nivel A1–C2
  (`Inglés C1, Francés B1`).
- **Salario mínimo** bruto anual en euros (0 = no importa).
- **Modalidades** aceptadas (ninguna marcada = cualquiera) y **ubicaciones** que te valen, separadas por comas.
- **Tipos de oferta**: `Nombre: palabra, palabra`, uno por línea. Una oferta recibe el tipo si su título o su
  texto cita alguna de esas palabras (por ejemplo `Data PO: data, datos, BI`).

Puedes tener varios perfiles (por ejemplo uno por puesto) y cambiar de uno a otro sin volver a buscar: las ofertas
se reevalúan al momento.

## Buscar

- Las **ofertas por fuente** van de 5 a 500 (50 por defecto). La **fecha** y **Solo remoto** se aplican a todas las fuentes.
- Debajo del formulario se ve el **coste estimado**. Por encima de 0,25 $ se pide confirmación.
- Si una fuente falla (token, saldo, límite de Apify o el propio Actor), las demás siguen y se avisa.
- **Solo novedades** (activada por defecto): si repites una búsqueda con las mismas palabras, ubicación, «Solo remoto»
  y fuentes, Grepleo pide únicamente lo publicado desde la última vez y lo suma a lo que ya tenías, así que gasta
  menos en Apify. Usa la ventana de fechas más corta que cubra el tiempo transcurrido (24 horas, semana o dos
  semanas); si pasó más tiempo, hace una búsqueda completa. Si ya elegiste una fecha más corta, manda la tuya. Al
  terminar indica cuántas ofertas son nuevas. Las ofertas de más de 60 días se retiran de la lista, salvo las
  favoritas y las postuladas. Desmárcala para volver a pedirlo todo.
- **Guardar** deja la búsqueda con un nombre para repetirla; la última búsqueda se recupera al abrir.

## Leer los resultados

- **✓** el criterio se cumple, **◐** lo cubres en parte (tu nivel es menor que lo que pide, o tienes algo parecido: otra nube, otro CI/CD…), **✗** no se cumple, **?** no se puede saber (la oferta no lo dice o es una ficha resumida).
- Los criterios son **lo que pide la oferta**: cada tecnología que cita, con más peso si la pide como requisito. Lo que tienes y la oferta no cita no cuenta en contra, y un hueco **resta pero no descarta**: las empresas piden perfiles ideales y luego ceden.
- **Encaje Alto** (≥ 80 %), **Medio** (≥ 55 %) y **Bajo**. **Sin datos**: no hubo nada que comprobar. Al pasar el ratón por el encaje sale lo que más te falta.
- Una **ficha resumida** (una oferta cuya fuente no trae la descripción completa) no la tiene: sus requisitos quedan en «?» y no cuentan en contra.
- Marca cada oferta como **Favorita**, **Postulada** o **Descartada**; por defecto se ven las **candidatas** (todas las que no has descartado).
- **Adaptar tu CV a una oferta**: rellena la sección **Currículum** de tu perfil (o elige un CV que ya tengas), elige la oferta y pulsa **Adaptar CV**. Se abre una ventana con un terminal donde corre tu CLI de IA (por defecto `claude`; configúrala en Preferencias con `{prompt}`, por ejemplo `codex {prompt}` u `opencode --prompt {prompt}`) con un mensaje definido: adapta tu CV base a la oferta sin inventar nada, en un formato apto para ATS, y lo escribe en `cv-adaptado.md`. Cuando exista, **Guardar CV como…** lo guarda en Markdown o como página `.html` para imprimir o guardar en PDF desde el navegador; **Abrir carpeta** abre la carpeta de esa oferta, donde se conservan las versiones anteriores. El mensaje se edita en Preferencias y puedes restablecerlo. Necesita `gir1.2-vte-3.91`.
- **Seguimiento de cada oferta** (pestañas «Seguimiento» y «Notas» del panel): elige la **fase del proceso** (en proceso, fase final, oferta recibida, contratado, suspendido, rechazado o retirado), escribe los **próximos pasos** y apunta en el **histórico** cada contacto, entrevista, prueba o examen con su fecha y detalle (se pueden editar y borrar). Con **Recordar el** eliges un día (o «Mañana», «En 3 días», «En una semana») y al abrir la aplicación se te avisa de los recordatorios que vencen. La pestaña «Notas» es un cuadro libre. Todo se guarda solo y no se incluye en los informes. La tabla muestra la fase bajo el estado, marca con un icono las ofertas con algo apuntado (con una alarma si el recordatorio vence) y los filtros **Proceso abierto** y **Con notas o seguimiento** las reúnen.

## Panorama

Cuenta los requisitos de tu catálogo en las ofertas con descripción completa y redacta conclusiones: lo más
pedido, lo que conoces y ninguna oferta cita, lo que dominas y pocas ofertas citan, reparto de encaje, remoto y salario. Las fichas resumidas no entran en estas cuentas. Las conclusiones van en un recuadro azul al final, con la primera línea resaltada.

**Qué te falta más veces** lista lo que piden tus ofertas y no cubres **con la misma cuenta que el encaje**: lo que no tienes, lo que cubres a medias (tu nivel es menor o tienes algo parecido) y lo que no llegas a cubrir del todo; tener la plataforma (AWS para EC2) o un término genérico cubierto (Terraform para «IaC») no cuenta como hueco. Va primero lo que más repiten las ofertas de encaje alto o medio, con cuántas lo piden como requisito. Se calcula en segundo plano y solo cuenta ofertas con descripción completa. Es un cuadro rojo con una barra por elemento: formarte en lo primero es lo que más subiría tu encaje.

**Tus puntos fuertes** es el cuadro verde contrario: lo que ya tienes (ejes de radar con nivel de 7 o más y tus habilidades técnicas) ordenado por cuántas ofertas lo piden, para que lo destaques en el CV y en las entrevistas. «CI» y «CD» por separado se cuentan como «CI/CD».

## Mercado

La pestaña **Mercado** muestra tus radares frente a lo que piden, de media, las ofertas que ves en la lista (cambia los filtros en «Ofertas» y vuelve a abrirla). Con el selector puedes quedarte solo con las de encaje alto o medio, o solo con las de **encaje bajo**: los radares y su leyenda «Lo que más te falta» muestran entonces todo lo que habría que aprender para llegar a las ofertas a las que hoy no llegas (tu plan de estudio). Sirve para ver en qué temas te quedas corto en conjunto y qué radares te aportan: uno cuyo polígono es casi un punto casi no aparece en las ofertas.

## Plan de estudio

Cada fila va coloreada según el **porcentaje de ofertas que la piden**, comparado con el mayor: **rojo** desde 2/3 (lo que más piden), **naranja** desde 1/3 y **verde** por debajo.

Pulsa **Estudiar** junto a una habilidad que te falta (en «Qué te falta más veces» del Panorama o en el plan de estudio de Mercado): ves las certificaciones oficiales de ese tema y enlaces que buscan cursos en Udemy y Coursera, en español y en inglés. La tabla de certificaciones se revisó en noviembre de 2026; comprueba en el enlace oficial que sigue vigente. Para ver todo lo que habría que aprender para llegar a las ofertas que hoy no te encajan, elige **Solo encaje bajo** en Mercado.

## Mapa

La pestaña **Mapa** pone en un mapa las ofertas de la lista (cambia los filtros en «Ofertas» y vuelve a abrirla). La primera vez que se ven ubicaciones nuevas, se buscan en segundo plano en Nominatim (una por segundo, así que con muchas ubicaciones distintas tarda unos minutos, y la siguiente vez ya están guardadas). Los puntos van apareciendo a medida que se encuentran. El color es el del mejor encaje del punto y el número, cuántas ofertas hay allí.

## Exportar

**Exportar → Informe HTML…** genera un fichero único que se abre en cualquier navegador y se puede enviar; **Tabla
CSV…** una hoja para el programa de hojas de cálculo. Se exporta **lo que se ve ahora**, con los filtros aplicados.

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
