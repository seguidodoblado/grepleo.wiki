# Instalación y configuración

## 1. Cuenta y token de Apify

Grepleo necesita un token de [Apify](https://apify.com/). El plan gratuito incluye 5 $ de crédito al mes, que
alcanzan para muchas búsquedas pequeñas.

1. Crea una cuenta en Apify.
2. Copia tu token de API desde *Settings → API & Integrations*.
3. En Grepleo: menú principal → **Preferencias** → pega el token y pulsa **Comprobar conexión**. Se guarda en el
   llavero del sistema.

Hace falta un llavero que implemente el servicio de secretos (GNOME Keyring, KWallet…); en Linux Mint y Ubuntu ya viene.

## 2. Paquete DEB (recomendado)

Descarga el `.deb` de la [última release](https://github.com/seguidodoblado/grepleo/releases) o constrúyelo:

```bash
git clone https://github.com/seguidodoblado/grepleo.git
cd grepleo
./build-deb.sh
sudo apt install ./grepleo_<versión>_all.deb
```

`apt` instala las dependencias: `python3-gi`, `python3-gi-cairo`, `gir1.2-gtk-4.0` y `python3-keyring` (y, recomendados, `gir1.2-vte-3.91` para el terminal del asistente de IA y `gir1.2-shumate-1.0` para la pestaña Mapa). El paquete instala el código en
`/usr/share/grepleo`, con su `copyright`, el `changelog` y las páginas de manual en inglés y español (`man grepleo`).

## 3. Entorno de desarrollo

PyGObject no se instala bien con `pip` en un entorno aislado; hay que heredar los paquetes del sistema:

```bash
sudo apt install python3-gi python3-gi-cairo gir1.2-vte-3.91 gir1.2-shumate-1.0 gir1.2-gtk-4.0 python3-keyring gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Ejecutar desde el código fuente:

```bash
sh i18n-compile.sh
python -m grepleo
```

## 4. Comprobaciones (para contribuir)

```bash
ruff check .
sh i18n-compile.sh && python -m pytest -q
./build-deb.sh && lintian --fail-on error ../grepleo_<versión>_all.deb
```

Las pruebas de la interfaz (`tests/test_gui.py`) abren la ventana real en un proceso aislado: sin red, con su propio
servidor X y bus D-Bus y con carpetas temporales. Necesitan además estos paquetes; si falta algo se omiten (con
`GREPLEO_REQUIRE_GUI=1`, como en el CI, fallan):

```bash
sudo apt install xvfb xauth dbus-daemon
```

En Ubuntu 24.04, AppArmor restringe los espacios de nombres sin privilegios que usan para quedarse sin red, y en ese
caso también se omiten.

El CI de GitHub ejecuta esas comprobaciones y sube el `.deb` como artefacto. Al subir una etiqueta `vX.Y.Z`, el
workflow CD ejecuta el CI sobre ese commit y, solo si pasa, comprueba que la etiqueta coincide con
`debian/changelog` y deja la release en borrador con ese mismo `.deb`, las notas y su SHA-256.

## 5. Traducciones

```bash
./i18n-extract.sh   # regenera po/grepleo.pot y actualiza po/*.po
# traduce a mano las cadenas nuevas o «fuzzy» en po/<idioma>.po
./i18n-compile.sh   # compila a .mo
LANGUAGE=en python -m grepleo   # probarlo
```

Más detalle en [`po/README.md`](https://github.com/seguidodoblado/grepleo/blob/main/po/README.md).

Ver también: [Guía de uso](es-01-5-guia-uso), [Solución de problemas](es-01-7-solucion-problemas).
