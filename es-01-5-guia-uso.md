# Guía de uso

## Primera vez

1. Guarda tu token de Apify en **Preferencias** (ver [Instalación y configuración](es-01-4-instalacion-configuracion)).
2. Crea tu perfil con **Nuevo** junto al desplegable *Perfil*.
3. Escribe el puesto en *Puesto o palabras clave*, elige ubicación y fuentes, y pulsa **Buscar**.

## Crear un perfil

- **Imprescindibles**: un requisito por línea. Los sinónimos se separan con `|`: `Power BI|powerbi|PBI`.
- **Deseables**: un requisito por línea; suman, pero su ausencia no descarta la oferta.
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
- **Guardar** deja la búsqueda con un nombre para repetirla; la última búsqueda se recupera al abrir.

## Leer los resultados

- **✓** el criterio se cumple, **✗** no se cumple, **?** no se puede saber (la oferta no lo dice o es una ficha resumida).
- **Encaje Alto**: puntúa alto y no falta ningún imprescindible. **Medio** y **Bajo** según el resto. **Sin datos**: no hubo nada que comprobar.
- Una **ficha resumida** (InfoJobs) no trae la descripción completa: sus requisitos quedan en «?» y no cuentan en contra.
- Marca cada oferta como **Favorita**, **Postulada** o **Descartada**; por defecto se ven las activas (sin descartar).

## Panorama

Cuenta los requisitos de tu catálogo en las ofertas con descripción completa y redacta conclusiones: lo más
pedido, lo que nadie pide, reparto de encaje, remoto y salario. Las fichas resumidas no entran en estas cuentas.

## Exportar

**Exportar → Informe HTML…** genera un fichero único que se abre en cualquier navegador y se puede enviar; **Tabla
CSV…** una hoja para el programa de hojas de cálculo. Se exporta **lo que se ve ahora**, con los filtros aplicados.

Ver también: [Solución de problemas](es-01-7-solucion-problemas), [Glosario](es-01-8-glosario).
