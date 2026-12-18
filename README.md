<div align="center">

# 📦 andro-libraries

> **Install Des Librairies Essentielles sous ANDROID en deux clics**
> *Install Essential Libraries on ANDROID in two clicks*

[![GitHub repo](https://img.shields.io/badge/GitHub-gunout%2Fandro--libraries-181717?style=for-the-badge&logo=github)](https://github.com/gunout/andro-libraries)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)](https://github.com/gunout/andro-libraries/pulls)
[![Made with ❤️](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F-red?style=for-the-badge)](#)

</div>

---

## 🚀 Présentation

**andro-libraries** est un script shell qui installe automatiquement un large ensemble de bibliothèques essentielles (avec leurs variantes statiques) sur **Android** (via Termux et le gestionnaire de paquets `apt`).

Le script `aptlibandro.sh` regroupe plus de **200 paquets** : `libcurl`, `libxml2`, `libsqlite`, `libpng`, `libgnutls`, `libsodium`, `libuv`, `libllvm`, `libx11`, etc., ainsi que leurs versions `-static`.

---

## 📋 Prérequis

- **Android** avec **Termux** installé (ou un environnement disposant d'`apt`)
- Accès à un dépôt `apt` fournissant les paquets listés
- Droits d'installation (root ou `proot-distro` selon votre configuration)

---

## ⚙️ Installation en deux clics

    chmod -x aptlibandro.sh
    bash aptlibandro.sh

> 💡 **Astuce :** `chmod -x` retire le bit exécutable ; le script reste lisible et peut être lancé avec `bash`.
> Si vous préférez l'exécuter directement : `chmod +x aptlibandro.sh && ./aptlibandro.sh`.

---

## 🧰 Contenu du script

Le script installe notamment :

| Catégorie | Exemples de bibliothèques |
|---|---|
| **Réseau / Web** | `libcurl`, `libnghttp2`, `libwebsockets`, `libmicrohttpd`, `libsoup` |
| **Cryptographie / Sécurité** | `libgnutls`, `libsodium`, `libnettle`, `libgpg-error`, `libksba`, `libsignal-protocol-c` |
| **Compression / Archives** | `libarchive`, `liblz4`, `liblzma`, `libbz2`, `libzopfli`, `libbzip` |
| **Images / Multimédia** | `libpng`, `libjpeg-turbo`, `libtiff`, `libwebp`, `libflac`, `libvorbis`, `libopus`, `libx264`, `libx265` |
| **XML / Texte / Données** | `libxml2`, `libxslt`, `libyaml`, `libjansson`, `libprotobuf`, `libsqlite` |
| **Interface graphique** | `libx11`, `libxcb`, `libcairo`, `librsvg`, `libpixman`, `libxft`, `libxrender` |
| **Outils / Divers** | `libllvm`, `libuv`, `libusb`, `libpcap`, `libgc`, `libffi`, `libevent` |

> ⚠️ Certains noms de paquets peuvent varier selon la distribution/dépôt. Le script est fourni **tel quel** ; adaptez-le à votre environnement si nécessaire.

---

## 🖥️ Utilisation

1. Clonez le dépôt :

       git clone https://github.com/gunout/andro-libraries.git
       cd andro-libraries

2. Lancez l'installation :

       chmod -x aptlibandro.sh
       bash aptlibandro.sh

3. Le script se termine par `exit`.

---

## 📁 Structure du dépôt

    andro-libraries/
    ├── LICENSE
    ├── README.md
    └── aptlibandro.sh

---

## 🤝 Contribution

Les contributions sont les bienvenues !

- 🐛 **Signaler un bug** : ouvrez une [issue](https://github.com/gunout/andro-libraries/issues)
- 🔧 **Proposer une amélioration** : soumettez une [pull request](https://github.com/gunout/andro-libraries/pulls)
- 📝 **Corriger un nom de paquet** : éditez `aptlibandro.sh` et proposez un PR

---

## 📄 Licence

Ce projet est distribué sous licence **MIT** — voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## ⭐ Remerciements

Merci à tous les mainteneurs des bibliothèques installées par ce script, ainsi qu'à la communauté **Termux / Android** pour leur travail continu.

---

<p align="center">
  <b>andro-libraries</b> — Install Des Librairies Essentielles sous ANDROID en deux clics 🇫🇷
</p>

<div align="center">

### 🇫🇷 Gunout · 2026

![Made in France](https://img.shields.io/badge/Made_in-France-002395?style=flat-square&labelColor=FFFFFF&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjYwMCIgZmlsbD0iIzAwMjM5NSIvPjxyZWN0IHdpZHRoPSI5MDAiIGhlaWdodD0iNDAwIiB5PSIxMDAiIGZpbGw9IiNmZmYiLz48cmVjdCB3aWR0aD0iOTAwIiBoZWlnaHQ9IjIwMCIgeT0iNDAwIiBmaWxsPSIjZWQyOTM5Ii8+PC9zdmc+)
![GitHub](https://img.shields.io/badge/GitHub-gunout-181717?style=flat-square&logo=github&logoColor=white)
![Year](https://img.shields.io/badge/2026-ED2939?style=flat-square&labelColor=FFFFFF)

<sub>© 2026 <strong>Gunout</strong> — Tous droits réservés.</sub>

</div>
