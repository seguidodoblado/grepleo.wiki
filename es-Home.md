# Grepleo

Aplicación de escritorio (GTK 4 + PyGObject, interfaz en español e inglés) que busca empleo en InfoJobs, Indeed,
LinkedIn, Tecnoempleo y Michael Page y comprueba qué criterios de tu perfil cumples en cada oferta.

---

## 🚀 Visión general

Grepleo lanza una búsqueda (puesto o palabras clave, ubicación, fecha) en cinco fuentes a la vez (cuatro mediante
Actors de [Apify](https://apify.com/) y Michael Page desde su web), une las ofertas repetidas y evalúa cada una frente a tu perfil con reglas
locales: qué cumples (✓), qué no (✗) y qué no se puede saber (?). Es una herramienta personal: no hay servidor ni
cuenta propia, solo tu token de Apify, y tu perfil no sale del equipo.

---

## 🌟 Características principales

- **Cinco fuentes, una búsqueda**, con control del gasto en Apify (estimación, confirmación y tope).
- **Criterios con honestidad**: lo que no se puede comprobar queda como «?» y no cuenta en tu contra.
- **Varios perfiles**, búsquedas guardadas y estado por oferta (favorita, postulada, descartada).
- **Habilidades con nivel**, **radares** por oferta, estimación **ATS**, **seguimiento** y asistente de **CV** con tu propia IA.
- **Panorama**, **Mercado** (plan de estudio) y **Mapa** de ofertas por color de encaje; **exportación** a HTML y CSV.
- **Español e inglés** con selector de idioma, y tema claro/oscuro desde Preferencias.

---

## 📘 Documentación

1. [Descripción del producto](es-01-1-descripcion-producto)
2. [Interfaz de usuario](es-01-2-interfaz-usuario)
3. [Especificaciones técnicas](es-01-3-especificaciones-tecnicas)
4. [Instalación y configuración](es-01-4-instalacion-configuracion)
5. [Guía de uso](es-01-5-guia-uso)
6. [Estructura de archivos](es-01-6-estructura-archivos)
7. [Solución de problemas](es-01-7-solucion-problemas)
8. [Glosario](es-01-8-glosario)
9. [Historial de versiones](es-01-9-historial-versiones)
10. [Ponderaciones y umbrales](es-01-10-ponderaciones-umbrales)

---

## 🛠️ Primeros pasos

1. **Apify**: crea una cuenta y copia tu token — ver [Instalación y configuración](es-01-4-instalacion-configuracion).
2. **Instalación**: el `.deb` y el entorno de desarrollo, en la misma página.
3. **Uso básico**: consulta la [Guía de uso](es-01-5-guia-uso).

---

## 🌐 Servicios de terceros

Las ofertas se obtienen con **Actors de la comunidad** de Apify que acceden a InfoJobs, Indeed, LinkedIn y Tecnoempleo. Esos
sitios restringen el acceso automatizado en sus condiciones de uso; el uso es personal y responsabilidad de quien
lo lanza, y los Actors pueden dejar de funcionar sin aviso. **Michael Page** se lee directamente de su web pública desde tu
equipo, sin Apify ni coste. La pestaña **Mapa** pide las imágenes y busca cada ubicación distinta, una vez, en **OpenStreetMap** (Nominatim); ver la política de privacidad.

---

## 🤝 Contribuir

El proyecto es personal, pero el código es público. Los informes de fallos y las propuestas pueden abrirse como
[issues en GitHub](https://github.com/seguidodoblado/grepleo/issues).

---

## 📄 Licencia

Este proyecto se distribuye bajo la [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (`COPYING` en el repositorio): uso libre para fines no comerciales.

---

## ❓ ¿Necesitas ayuda?

1. Consulta [Solución de problemas](es-01-7-solucion-problemas).
2. Revisa el [Glosario](es-01-8-glosario).
3. Abre un issue en el repositorio si no encuentras respuesta.

---

## 📅 Historial de versiones

Consulta [Historial de versiones](es-01-9-historial-versiones) o el `CHANGELOG.md` completo del repositorio.

---

**Última actualización**: 2026-12-08
