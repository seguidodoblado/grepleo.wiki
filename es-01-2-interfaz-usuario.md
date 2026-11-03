# Interfaz de usuario

## Ventana principal

De arriba abajo:

1. **Cabecera**: el menú principal (**Preferencias** y **Acerca de Grepleo**) y el menú **Exportar** (informe HTML o
   tabla CSV de lo que se ve ahora).
2. **Perfil** (desplegable con **Nuevo**, **Editar** y **Borrar**) y **búsquedas guardadas** (desplegable con
   **Guardar** y borrar). La entrada «(Búsqueda nueva)» limpia el formulario y la última búsqueda se recupera al abrir.
3. **Formulario de búsqueda**: *Puesto o palabras clave*, ubicación, fecha de publicación (cualquiera, últimas 24
   horas, última semana, último mes), **Solo remoto**, ofertas por fuente, las casillas de InfoJobs, Indeed y
   LinkedIn y el botón **Buscar**. Debajo se muestra el **coste estimado** en Apify.
4. **Pestañas «Ofertas» y «Panorama»**.

## Ofertas

- **Tabla** con empresa y puesto, tipo de oferta, **encaje** (Alto/Medio/Bajo/Sin datos), criterios cumplidos
  (por ejemplo `4/6`), fuente y fecha. Se ordena por cualquier columna.
- **Filtros**: texto libre (empresa, puesto o requisito), encaje, tipo y estado (activas, todas, favoritas,
  postuladas, descartadas). El contador muestra «X de Y ofertas».
- **Detalle** de la oferta elegida: lista de criterios con ✓ / ✗ / ? y el motivo de cada uno, el perfil con el que
  se evaluó, el aviso de **ficha resumida** o **posiblemente cerrada** y **salario estimado** cuando el portal lo
  estima. Botones para marcar **Favorita**, **Postulada**, **Descartar**, **Quitar marca** y **Abrir oferta** en el navegador.

## Panorama

Barras con los requisitos más pedidos **solo sobre las ofertas con descripción completa**, y debajo conclusiones
redactadas contando: lo más pedido, lo que nadie pide, el reparto de encaje, cuántas ofertas son en remoto y
cuántas publican salario.

## Editor de perfil

Nombre, quién eres, años de experiencia, estudios (Sin indicar, FP, Grado, Máster), idiomas con nivel A1–C2,
salario mínimo bruto anual, imprescindibles, deseables, lo que prefieres que no aparezca, modalidades aceptadas,
ubicaciones, tipos de oferta y notas. Los detalles están en [Guía de uso](es-01-5-guia-uso).

## Preferencias

Idioma (Sistema, Español, English), tema (Sistema, Claro, Oscuro), token de Apify (con **Comprobar conexión** y
**Olvidar el token**) y gasto máximo por búsqueda. El idioma y el tema se aplican **reiniciando** la aplicación, y
Grepleo lo hace solo al pulsar Aceptar.

Ver también: [Especificaciones técnicas](es-01-3-especificaciones-tecnicas).
