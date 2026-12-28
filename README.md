<div align="center">

# Carlos da Costa

**Applications Windows natives et développement web**

Développeur autodidacte basé en France, je conçois des applications utiles en m'intéressant autant à leur architecture, leurs données et leurs tests qu'à leur interface.

Projet de poursuite d'études en informatique

[Projets](#projets) · [Contributions](#contributions-open-source) · [Compétences](#compétences) · [Parcours](#parcours) · [English](#english)

</div>

---

## Projets

### [Velora : client de bureau pour Discord](https://github.com/carlxwj/velora)

Application Windows native écrite en Rust, sans Electron ni navigateur intégré. C'est une version modifiée de [RustCord](https://github.com/VRonGitHub/RustCord), un projet de VRonGitHub.

- **Mes ajouts :** thème « Liquid Glass », nouvelle page vocale, éditeur de profil, lecteur de musique, traduction française, logo et icônes.
- **Technologies :** Rust, egui, OpenGL et GLSL.
- **Précision :** client non officiel. Les conditions de Discord n'autorisent pas les clients tiers ; un mode démo permet de l'essayer sans compte.

[Code source](https://github.com/carlxwj/velora) · [Télécharger](https://github.com/carlxwj/velora/releases/latest) · [Build Windows](https://github.com/carlxwj/velora/actions/workflows/windows.yml)

### [Kortiz : dépenses partagées](https://github.com/carlxwj/kortiz)

Application web collaborative et multilingue pour organiser des dépenses, préparer des budgets, suivre les soldes et enregistrer des confirmations de remboursement.

- **Technologies :** JavaScript, HTML/CSS, Firebase Authentication, Firestore et Cloud Functions.
- **Enjeux techniques :** calculs financiers, règles d'accès, états de remboursement, communication et tests de régression.
- **Précision :** Kortiz ne reçoit, ne conserve et ne transfère pas d'argent.

[Code source](https://github.com/carlxwj/kortiz) · [Site public](https://kortiz-de19f.web.app/) · [Tests automatisés](https://github.com/carlxwj/kortiz/actions/workflows/checks.yml) · [Étude de cas (PDF)](https://github.com/carlxwj/kortiz/blob/main/docs/ETUDE_DE_CAS_TECHNIQUE_KORTIZ.pdf)

### [Orbit 2.0 : application de bureau Windows](https://github.com/carlxwj/orbit-windows)

Tableau de bord natif pour explorer les informations matérielles d'un PC, les performances et les périphériques depuis une interface Electron.

- **Technologies :** Electron, React, TypeScript, C# et API Windows.
- **Enjeux techniques :** architecture desktop, communication IPC, collecte système, données indisponibles et compatibilité.
- **État :** code et compilation Windows automatisée disponibles ; validation sur différents matériels encore en cours.

[Code source](https://github.com/carlxwj/orbit-windows) · [Tests](https://github.com/carlxwj/orbit-windows/actions/workflows/checks.yml) · [Build Windows](https://github.com/carlxwj/orbit-windows/actions/workflows/windows.yml) · [Étude de cas (PDF)](https://github.com/carlxwj/orbit-windows/blob/main/docs/ETUDE_DE_CAS_TECHNIQUE_ORBIT_2.pdf)

### [Moussa Toure : portfolio d'acteur et CMS](https://github.com/carlxwj/moussa-toure-portfolio-code)

Portfolio bilingue avec interface d'administration pour gérer les projets, expériences, galeries et contenus professionnels sans modifier le code.

- **Technologies :** React, TypeScript, Vite, Firebase, Cloudinary et Cloudflare.
- **Enjeux techniques :** expérience utilisateur, gestion de contenus, authentification, permissions et stockage de médias.
- **Confidentialité :** le dépôt public présente une édition de démonstration, sans les photos, le CV ni les données de production de l'acteur. Le dépôt original reste privé.

[Code public de démonstration](https://github.com/carlxwj/moussa-toure-portfolio-code) · [Site de l'acteur](https://moussatoure-actor.web.app/) · [Tests](https://github.com/carlxwj/moussa-toure-portfolio-code/actions/workflows/checks.yml) · [Étude de cas (PDF)](https://github.com/carlxwj/moussa-toure-portfolio-code/blob/main/docs/ETUDE_DE_CAS_TECHNIQUE_MOUSSA_TOURE.pdf)

### AIO Changer : écran de watercooler (code non publié)

Remplaçant léger du logiciel Thermalright pour l'écran LCD de mon watercooler, écrit en Rust. Les images sont converties une seule fois, puis envoyées en USB par un petit programme sans fenêtre. Sur mon PC, il utilise 0,55 % d'un cœur du processeur, contre 18 % pour le logiciel d'origine.

## Contributions open source

- **[Rustify](https://github.com/Davidonchik/rustify)**, lecteur de musique non officiel en Rust : [traduction française](https://github.com/Davidonchik/rustify/pull/61), intégrée au projet en décembre 2026. Une [deuxième proposition](https://github.com/Davidonchik/rustify/pull/67), dont la recherche dans les playlists, est en attente.

## Compétences

| Domaine | Outils et technologies |
| --- | --- |
| Frontend | JavaScript, TypeScript, React, HTML, CSS, Vite |
| Backend et données | Firebase Authentication, Cloud Firestore, Cloud Functions |
| Applications Windows | Rust, egui, Electron, C#, API système, USB |
| Outils de développement | Git, GitHub, Node.js, npm |
| Qualité | Tests automatisés, GitHub Actions, documentation, règles de sécurité |

## Parcours

Je développe ces projets de manière autodidacte tout en préparant le baccalauréat général en candidat libre. Mon objectif est de poursuivre des études en informatique en France et de renforcer mes connaissances en **algorithmique, Python, structures de données et mathématiques**.

Je privilégie des réalisations dont je peux expliquer le fonctionnement, les choix techniques et les limites. Les dépôts publics présentent le code et la documentation disponibles ; ils ne constituent pas une garantie que chaque fonctionnalité a été validée en production.

<details>
<summary><strong>English</strong></summary>

I am Carlos da Costa, a self-taught developer based in France, preparing for university studies in computer science. I build web and Windows applications with a focus on architecture, data, testing, and user experience.

**Featured projects**

- **[Velora](https://github.com/carlxwj/velora):** native, unofficial Discord client for Windows, written in Rust. It is a modified version of RustCord, with a Liquid Glass theme, a new voice page and a French translation.
- **[Kortiz](https://github.com/carlxwj/kortiz):** multilingual shared-expense tracking and group coordination platform built with JavaScript and Firebase. It does not handle money transfers.
- **[Orbit 2.0](https://github.com/carlxwj/orbit-windows):** Windows desktop system dashboard built with Electron, React, TypeScript, and C#.
- **[Moussa Toure CMS](https://github.com/carlxwj/moussa-toure-portfolio-code):** bilingual actor portfolio with a custom content management interface. The public code contains demo data only; original media and production content remain private.
- **AIO Changer** (code not published): a lightweight Rust replacement for the software that drives my CPU cooler's LCD screen.

I also contributed the [French translation](https://github.com/Davidonchik/rustify/pull/61) of Rustify, merged in December 2026.

My next step is to strengthen my foundations in algorithms, Python, data structures, and mathematics before studying computer science in France.

</details>

---

<div align="center">

**Concevoir, comprendre, tester et améliorer.**

</div>
