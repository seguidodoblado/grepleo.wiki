# Grepleo

Desktop application (GTK 4 + PyGObject, Spanish and English interface) that searches jobs on InfoJobs, Indeed,
LinkedIn, Tecnoempleo and Michael Page and checks which criteria of your profile you meet in each offer.

---

## 🚀 Overview

Grepleo runs a search (position or keywords, location, date) on five sources at once (four through
[Apify](https://apify.com/) Actors, plus Michael Page from its website), merges repeated offers and evaluates each one against your profile with
local rules: what you meet (✓), what you don't (✗) and what can't be known (?). It is a personal tool: there is no
server or account of its own, just your Apify token, and your profile never leaves your computer.

---

## 🌟 Main features

- **Five sources, one search**, with spending control on Apify (estimate, confirmation and cap).
- **Honest criteria**: what can't be checked stays "?" and doesn't count against you.
- **Several profiles**, saved searches and per-offer state (favourite, applied, discarded).
- **Skills with a level**, per-offer **radars**, **ATS** estimate, **follow-up** and a **CV** assistant with your own AI.
- **Overview**, **Market** (study plan) and a **Map** of offers by fit colour; **export** to HTML and CSV.
- **Spanish and English** with a language selector, and a light/dark theme from Preferences.

---

## 📘 Documentation

1. [Product description](en-01-1-product-description)
2. [User interface](en-01-2-user-interface)
3. [Technical specifications](en-01-3-technical-specifications)
4. [Installation & setup](en-01-4-installation-and-setup)
5. [Usage guide](en-01-5-usage-guide)
6. [File structure](en-01-6-file-structure)
7. [Troubleshooting](en-01-7-troubleshooting)
8. [Glossary](en-01-8-glossary)
9. [Version history](en-01-9-version-history)
10. [Weights & Thresholds](en-01-10-weights-and-thresholds)

---

## 🛠️ Getting started

1. **Apify**: create an account and copy your token — see [Installation & setup](en-01-4-installation-and-setup).
2. **Installation**: the `.deb` and the development environment, on the same page.
3. **Basic use**: see the [Usage guide](en-01-5-usage-guide).

---

## 🌐 Third-party services

Offers are fetched with **community Actors** from Apify that access InfoJobs, Indeed, LinkedIn and Tecnoempleo. Those sites
restrict automated access in their terms of use; use is personal and the responsibility of whoever runs it, and
the Actors may stop working without notice. **Michael Page** is read directly from its public website on your computer, without Apify or any cost. The **Map** tab requests the images and looks up each distinct location, once, in **OpenStreetMap** (Nominatim); see the privacy policy.

---

## 🤝 Contributing

The project is personal, but the code is public. Bug reports and suggestions can be opened as
[GitHub issues](https://github.com/seguidodoblado/grepleo/issues).

---

## 📄 License

This project is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) (`COPYING` in the repository): free use for noncommercial purposes.

---

## ❓ Need help?

1. See [Troubleshooting](en-01-7-troubleshooting).
2. Check the [Glossary](en-01-8-glossary).
3. Open an issue in the repository if you can't find an answer.

---

## 📅 Version history

See [Version history](en-01-9-version-history) or the full `CHANGELOG.md` in the repository.

---

**Last updated**: 2026-12-08
