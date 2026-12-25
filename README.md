# Ilian El Bouazzaoui Prieur

**Systèmes · Réseaux · Cybersécurité · Ingénierie Logicielle (Local-First)**  
*Systems, Networks, Security & Zero-Daemon Software Engineering — BUT Informatique (IUT d'Orsay, Université Paris-Saclay)*

**[Portfolio](https://ilian-portfolio-kohl.vercel.app)** · **[Démos I&K](https://ik-demos.pages.dev/)** · **[LinkedIn](https://www.linkedin.com/in/ilian-ebp)** · **[GitHub](https://github.com/ilian21012005-bit)**

> **Disponible en stage (4 mois) :** 18 janvier – 14 mai 2027 · SOC, systèmes ou sécurité réseau · Île-de-France · Français / Anglais B2  
> *Seeking a 4-month internship (18 January – 14 May 2027) in SOC, systems or network security · Île-de-France · French (native) / English (B2)*

---

Je conçois des outils **locaux, rapides et vérifiables** : moteurs de sauvegarde et coffres chiffrés sans démon, utilitaires Windows natifs (C++ / C#), plateformes web/CLI durcies et architectures réseau/SOC. Priorité aux primitives sobres, au moindre privilège et aux tests déterministes.

*I build **local-first, verifiable software** — zero-daemon backup & encrypted vault engines, native Windows utilities (C++ / C#), hardened CLI/web tools, and network/security labs focused on defense-in-depth and deterministic verification.*

---

## Projets phares / Flagship Repositories

| Projet | Release | Stack | Ce que ça fait / Engineering Highlights |
|---|---|---|---|
| **[SnapVault](https://github.com/ilian21012005-bit/snapvault)** | [![SnapVault release](https://img.shields.io/github/v/release/ilian21012005-bit/snapvault?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/snapvault/releases/tag/v0.3.0) | `Python 3.12+ (stdlib)` · `SQLite` | Moteur de sauvegarde CAS **zéro dépendance** (`v0.3.0`, wheel/sdist + `CHECKSUMS.sha256`) : découpage Gear CDC (64–512 KiB) benchmarké, `zlib`, écritures atomiques (`fsync` + `0600`), anti-bitrot SHA-256 (`verify` / `doctor`), rétention GFS, `restore-file`, `diff` CLI/API/UI et dashboard loopback durci. |
| **[VaultDesk](https://github.com/ilian21012005-bit/vaultdesk)** | [![VaultDesk release](https://img.shields.io/github/v/release/ilian21012005-bit/vaultdesk?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/vaultdesk/releases/tag/v0.3.0) | `Python 3.14+` · `Starlette` · `SQLite FTS5` · `bwrap` | Coffre personnel chiffré **sans démon** (`v0.3.0`, wheel/sdist + `CHECKSUMS.sha256`) : `AES-256-GCM` + `Argon2id` + `HKDF-SHA256`, index FTS5 en RAM, audit chaîné `HMAC-SHA256`, extraction PDF isolée (`bwrap` + `prlimit`), registre financier exact (`Decimal`), CLI `restore-backup` / `edit-doc` / `delete-doc` / `stats`. |
| **[TaskbarClear](https://github.com/ilian21012005-bit/taskbar-clear)** | [![TaskbarClear release](https://img.shields.io/github/v/release/ilian21012005-bit/taskbar-clear?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/taskbar-clear/releases/tag/v1.4.2) | `C++` · `Win32` · `XAML TAP` | Barre des tâches Windows 11 (22H2+/25H2) 100 % transparente **sans processus résident** (`v1.4.2`, archive `win-x64`) : injection one-shot (~200 ms au logon) ciblant `BackgroundFill` dans `explorer.exe`, binaires vérifiés par SHA-256 + attestation de provenance build, zéro télémétrie. |
| **[Karu](https://github.com/ilian21012005-bit/karu)** | [![Karu release](https://img.shields.io/github/v/release/ilian21012005-bit/karu?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/karu/releases/tag/v1.2.0) | `C#` · `.NET` · `NVENC` · `FFmpeg` · `LibVLC` | Replay buffer Windows MIT sans overlay ni injection (`v1.2.0`, `Karu-Setup-1.2.0.exe` + `.sha256`) : Desktop Duplication `ddagrab` + NVENC, `NAudio 2.4.0`, `MainWindow` modularisé en 5 classes partielles, couverture Cobertura en CI, bibliothèque locale (trim, tags, OCR killfeed). |
| **[Career Copilot FR](https://github.com/ilian21012005-bit/career-copilot-fr)** | [![Career Copilot FR release](https://img.shields.io/github/v/release/ilian21012005-bit/career-copilot-fr?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/career-copilot-fr/releases/tag/v6.1.0)<br>[![PyPI](https://img.shields.io/pypi/v/career-copilot-fr?style=flat-square&label=pypi&color=24292f)](https://pypi.org/project/career-copilot-fr/) | `Python` · `FastAPI` · `SQLite WAL/FTS5` · `TypeScript` | Copilote open source (AGPL-3.0) **100 % local et zero-PII** (`v6.1.0` sur PyPI + GitHub Releases, extensions Chrome/Firefox ZIP, conformité SIL OFL 1.1) : filtrage bi-zone, score XAI, prospection SIRENE, dossiers PDF A4 (Typst) et [démo statique sans inscription](https://ilian21012005-bit.github.io/career-copilot-fr/). |
| **[ZeroStrike](https://github.com/ilian21012005-bit/ZeroStrike)** | [![ZeroStrike release](https://img.shields.io/github/v/release/ilian21012005-bit/ZeroStrike?style=flat-square&label=v&color=24292f)](https://github.com/ilian21012005-bit/ZeroStrike/releases/tag/v1.0.1) | `Node.js` · `Socket.io` · `Phaser 3` · `SQLite` | Jeu de tir tactique LAN jusqu'à 40 joueurs (`v1.0.1`, MIT + `NOTICE.md`, `CHECKSUMS.sha256`) : serveur autoritaire (~60 TPS), manettes mobiles (Nipple.js), classement `sql.js`, `-1 328` fichiers Kenney dupliqués purgés, WebP `-95,5 %`, 0 vuln prod (`npm audit --omit=dev`). |
| **[ilian-portfolio](https://github.com/ilian21012005-bit/ilian-portfolio)** | — | `Next.js 16` · `TypeScript` · `Tailwind CSS` | Portfolio bilingue FR/EN documentant mes projets logiciels et labs infrastructure/cybersécurité (`gns3-datatricks-site-to-site` multi-sites MikroTik IPsec IKEv2 — dépôt privé, MITRE ATT&CK / Wireshark / Suricata, Active Directory, Prometheus/Grafana, Kubernetes). |
| **[Démos I&K](https://ik-demos.pages.dev/)** *(vitrine)* | — | `Astro 7` · `Tailwind CSS v4` · `Cloudflare Pages` | Galerie statique de 8 modèles en marque blanche conformes WCAG 2.2 AA pour commerces et services locaux (dépôt `demo-ik` privé ; dépôt historique `sites-commerces` archivé). |

---

## Domaines & Stack Technique

- **Systèmes, Réseaux & Sécurité :** Linux (Fedora, `systemd`, `bwrap`), Windows Internals (Win32, PowerShell, Active Directory / GPO), MikroTik / RouterOS, VLAN, VPN IPsec IKEv2, Tailscale, Wireshark, Suricata, MITRE ATT&CK, Prometheus / Grafana, Docker, Kubernetes.
- **Langages :** Python (3.12–3.14), C / C++, C# (.NET), TypeScript / JavaScript, SQL (SQLite WAL/FTS5, PostgreSQL, MySQL), Bash / PowerShell, Luau.
- **Sécurité applicative & Qualité :** cryptographie appliquée (`AES-256-GCM`, `Argon2id`, `HKDF`, `HMAC-SHA256`), sandboxing, durcissement HTTP (CSP stricte, CSRF, cookies `HttpOnly`/`SameSite=Strict`, loopback-only), `pytest`, `ruff`, `ty`, `biome`, Playwright, GitHub Actions, `gitleaks`.

---

## Principes d'ingénierie

1. **Local-first & zero-daemon par défaut** — privilégier la bibliothèque standard, SQLite WAL/FTS5 et l'exécution à la demande plutôt que des services résidents inutiles.
2. **Défense en profondeur** — pas de secrets dans Git, écritures atomiques (`0600`), chemins canonisés anti-traversal, isolation des parseurs non fiables.
3. **Preuves exécutables** — vérifications déterministes (tests unitaires/intégration, contrôles d'intégrité SHA-256, CI reproductible) plutôt que des promesses.
