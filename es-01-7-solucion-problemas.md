# Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| «Falta el token de Apify» | Aún no hay token. Añádelo en **Preferencias** y pulsa **Comprobar conexión**. |
| «No hay un llavero disponible» | Falta un servicio de secretos. Instala y arranca GNOME Keyring (`gnome-keyring`) o KWallet e inicia sesión de nuevo. |
| «El token de Apify no es válido» (401) | Token mal copiado o revocado. Copia uno nuevo desde *Settings → API & Integrations* de Apify. |
| Error 402 o «sin saldo» | Se agotó el crédito mensual del plan. Espera al siguiente ciclo o amplía el plan en Apify. |
| «Apify limita las peticiones» (429) | Demasiadas búsquedas seguidas. Espera un poco. |
| «La búsqueda tardó demasiado» (408) | Apify cortó la ejecución. Reduce las ofertas por fuente o repite la búsqueda. |
| Una fuente no devuelve nada | Los Actors son de la comunidad y pueden cambiar o dejar de funcionar. Prueba las otras fuentes y mira el Actor en Apify. |
| Casi todo sale «?» en una oferta | Es una ficha resumida: su fuente no trajo la descripción completa. Con InfoJobs ya no debería pasar; las ofertas de InfoJobs guardadas con el Actor anterior siguen siendo resumidas hasta que repitas la búsqueda sin «Solo novedades». |
| El encaje no refleja una oferta que sí encaja | La evaluación es por palabras. Añade sinónimos con `|` al requisito (`CRM|Salesforce`). |
| El panorama sale vacío | No hay ofertas con descripción completa en la muestra; incluye Indeed o LinkedIn. |
| La pestaña Mapa dice que instales un paquete | Falta `gir1.2-shumate-1.0`: `sudo apt install gir1.2-shumate-1.0` y reinicia Grepleo. |
| El mapa se ve gris o sin imágenes | Sin conexión, o OpenStreetMap no responde: los puntos siguen en su sitio y las imágenes llegan al volver la red. |
| Faltan puntos en el mapa y pone «no se pudo seguir buscando» | Nominatim no respondió o limitó las peticiones: lo ya encontrado queda guardado; abre la pestaña de nuevo más tarde y continúa. |
| Abre en inglés o en español sin querer | **Preferencias → Idioma**, y reinicia (se hace solo al aceptar). |
| No se abre, o la ventana se cierra y la aplicación sigue en marcha | Puede quedar un proceso colgado que mantiene la instancia única: al lanzar la aplicación de nuevo solo se avisa a ese proceso y no aparece ninguna ventana. Ciérralo con `pkill -f '^grepleo -m grepleo'` y vuelve a abrirla. Antes, si puedes, pídele que vuelque lo que hace con `pkill -USR1 -f '^grepleo -m grepleo'`: queda en el registro. |
| La aplicación se cierra de golpe | Mira el final de `~/.local/share/grepleo/grepleo.log`: un *Fatal Python error: Segmentation fault* con su traza dice dónde se cayó. Al informar, adjunta esas líneas. |
| Un fallo que no se ve | Los errores se guardan en `~/.local/share/grepleo/grepleo.log` (lanzada desde el menú, su salida de errores iría a `/dev/null`). Al informar de un fallo, adjunta las últimas líneas. Desde un terminal (`grepleo`) los errores salen en él. |
| La tilde queda flotando y se pierde la letra (IBus y GTK 4) | Corregido en la 0.1.1: actualiza. |
| No puedo escribir en japonés, chino o coreano | Si la sesión usa `GTK_IM_MODULE=ibus`, Grepleo usa el método de entrada integrado de GTK, así que dentro de la aplicación no funcionan los motores de IBus. Tildes, ñ, Compose y el cambio de distribución sí. |
| Tema o iconos raros | **Preferencias → Tema** (Sistema, Claro, Oscuro). |

Para informar de un fallo, abre un [issue](https://github.com/seguidodoblado/grepleo/issues) con la versión
(**Acerca de Grepleo**) y el mensaje. No pegues tu token. Ver también: [Guía de uso](es-01-5-guia-uso).
