# Installation & setup

## 1. Apify account and token

Grepleo needs an [Apify](https://apify.com/) token. The free plan includes $5 of credit per month, enough for many
small searches.

1. Create an Apify account.
2. Copy your API token from *Settings → API & Integrations*.
3. In Grepleo: main menu → **Preferences** → paste the token and press **Check connection**. It is stored in the
   system keyring.

A keyring implementing the secret service is required (GNOME Keyring, KWallet…); Linux Mint and Ubuntu ship one.

## 2. DEB package (recommended)

Download the `.deb` from the [latest release](https://github.com/seguidodoblado/grepleo/releases) or build it:

```bash
git clone https://github.com/seguidodoblado/grepleo.git
cd grepleo
./build-deb.sh
sudo apt install ./grepleo_<version>_all.deb
```

`apt` installs the dependencies: `python3-gi`, `python3-gi-cairo`, `gir1.2-gtk-4.0` and `python3-keyring` (and, recommended, `gir1.2-vte-3.91` for the AI assistant terminal and `gir1.2-shumate-1.0` for the Map tab). The package installs the code
in `/usr/share/grepleo`, with its `copyright`, the `changelog` and man pages in English and Spanish (`man grepleo`).

## 3. Development environment

PyGObject does not install well with `pip` in an isolated environment; system packages must be inherited:

```bash
sudo apt install python3-gi python3-gi-cairo gir1.2-vte-3.91 gir1.2-shumate-1.0 gir1.2-gtk-4.0 python3-keyring gettext
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Run from the source code:

```bash
sh i18n-compile.sh
python -m grepleo
```

## 4. Checks (for contributing)

```bash
ruff check .
sh i18n-compile.sh && python -m pytest -q
./build-deb.sh && lintian --fail-on error ../grepleo_<version>_all.deb
```

The interface tests (`tests/test_gui.py`) open the real window in an isolated process: no network, its own X server
and D-Bus bus, and temporary folders. They also need these packages; if something is missing they are skipped (with
`GREPLEO_REQUIRE_GUI=1`, as in CI, they fail):

```bash
sudo apt install xvfb xauth dbus-daemon
```

On Ubuntu 24.04, AppArmor restricts the unprivileged namespaces they use to cut off the network, and in that case they
are skipped too.

GitHub CI runs those checks and uploads the `.deb` as an artifact. When a `vX.Y.Z` tag is pushed, the CD workflow
runs the CI on that commit and, only if it passes, checks that the tag matches `debian/changelog` and leaves the
release as a draft with that same `.deb`, the notes and its SHA-256.

## 5. Translations

```bash
./i18n-extract.sh   # regenerates po/grepleo.pot and updates po/*.po
# translate new or fuzzy strings by hand in po/<language>.po
./i18n-compile.sh   # compiles to .mo
LANGUAGE=en python -m grepleo   # try it
```

More detail in [`po/README.md`](https://github.com/seguidodoblado/grepleo/blob/main/po/README.md).

See also: [Usage guide](en-01-5-usage-guide), [Troubleshooting](en-01-7-troubleshooting).
