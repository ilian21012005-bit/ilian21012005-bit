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

| Projet | Stack | Ce que ça fait / Engineering Highlights |
|---|---|---|
| **[SnapVault](https://github.com/ilian21012005-bit/snapvault)** | `Python 3.12+ (stdlib)` · `SQLite` | Moteur de sauvegarde CAS **zéro dépendance** : découpage Gear CDC (64–512 KiB), compression `zlib`, écritures atomiques (`fsync` + `0600`), anti-bitrot SHA-256 (`verify` / `doctor`), rétention GFS, `.snapvaultignore`, CLI et dashboard loopback durci. |
| **[VaultDesk](https://github.com/ilian21012005-bit/vaultdesk)** | `Python 3.14+` · `Starlette` · `SQLite FTS5` · `bwrap` | Coffre personnel chiffré **sans démon** (`AES-256-GCM` + `Argon2id` + sous-clés `HKDF-SHA256`), index FTS5 strictement en RAM, journal d'audit chaîné `HMAC-SHA256`, extraction PDF isolée via `bwrap` + `prlimit`, registre financier en centimes exacts (`Decimal`) et sauvegardes `.tar.gz` vérifiables en mémoire. |
| **[TaskbarClear](https://github.com/ilian21012005-bit/taskbar-clear)** | `C++` · `Win32` · `XAML TAP` | Barre des tâches Windows 11 (22H2+/25H2) 100 % transparente **sans processus résident** : injection one-shot (~200 ms au logon) ciblant `BackgroundFill` dans `explorer.exe`, binaires vérifiés par SHA-256, zéro télémétrie. |
| **[Karu](https://github.com/ilian21012005-bit/karu)** | `C#` · `.NET` · `NVENC` · `FFmpeg` · `LibVLC` | Replay buffer Windows léger sans overlay ni injection dans le jeu (Desktop Duplication `ddagrab` + encodage matériel NVIDIA NVENC), raccourci global `RegisterHotKey`, bibliothèque locale (trim, tags, OCR killfeed) et installateur Inno Setup. |
| **[Career Copilot FR](https://github.com/ilian21012005-bit/career-copilot-fr)** | `Python` · `FastAPI` · `SQLite WAL/FTS5` · `TypeScript` | Copilote open source (AGPL-3.0) **100 % local et zero-PII** pour stages, alternances et jobs étudiants : filtrage bi-zone, score explicable (XAI), prospection PME via SIRENE, génération de dossiers PDF A4 (Typst), extension MV3 et [démo statique sans inscription](https://ilian21012005-bit.github.io/career-copilot-fr/). |
| **[ZeroStrike](https://github.com/ilian21012005-bit/ZeroStrike)** | `Node.js` · `Socket.io` · `Phaser 3` · `SQLite` | Jeu de tir tactique LAN jusqu'à 40 joueurs : serveur autoritaire (~60 TPS), grand écran Phaser 3 + smartphones manettes (Nipple.js), classement SQLite (`sql.js`), contrôles CORS / rate-limit et déploiement Docker / Render. |
| **[ilian-portfolio](https://github.com/ilian21012005-bit/ilian-portfolio)** | `Next.js 16` · `TypeScript` · `Tailwind CSS` | Portfolio bilingue FR/EN documentant mes projets logiciels et labs infrastructure/cybersécurité (`gns3-datatricks-site-to-site` multi-sites MikroTik IPsec IKEv2 — dépôt privé, MITRE ATT&CK / Wireshark / Suricata, Active Directory, Prometheus/Grafana, Kubernetes). |
| **[Démos I&K](https://ik-demos.pages.dev/)** *(vitrine)* | `Astro 7` · `Tailwind CSS v4` · `Cloudflare Pages` | Galerie statique de 8 modèles en marque blanche conformes WCAG 2.2 AA pour commerces et services locaux (dépôt `demo-ik` privé ; dépôt historique `sites-commerces` archivé). |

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
