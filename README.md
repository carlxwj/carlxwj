<div align="center">

# Carlos da Costa

**Applications Windows natives et développement web**

Développeur autodidacte en France. J'écris des applications Windows légères en Rust et des sites web en TypeScript.
Je prépare le bac en candidat libre, avant des études d'informatique.

[Projets](#projets) · [Contributions](#contributions-open-source) · [Compétences](#compétences) · [Parcours](#parcours) · [English](#english)

</div>

---

## Projets

### [Orbit : tout-en-un pour Windows 11](https://github.com/carlxwj/orbit-rust)

Application native en Rust qui affiche l'état du PC en direct, réinstalle ses applis après un formatage, règle Windows et le répare. Un seul fichier `.exe`, sans installation.

[![Accueil d'Orbit, avec des données de démonstration](https://raw.githubusercontent.com/carlxwj/orbit-rust/main/docs/accueil.png)](https://github.com/carlxwj/orbit-rust)

- **Mesures :** processeur, carte graphique, mémoire, disques et réseau. Une donnée que Windows ne fournit pas est affichée comme manquante, jamais inventée.
- **Réglages :** 93, chacun avec son effet et son risque. L'état d'avant est noté avant chaque changement, pour pouvoir l'annuler.
- **Technologies :** Rust, API Windows, PowerShell, tests automatisés.
- **Origine :** réécriture d'[Orbit 2.0](https://github.com/carlxwj/orbit-windows), ma première version en Electron, React et C#. Une partie des réglages vient de projets sous licence MIT, cités dans le dépôt.

[Code source](https://github.com/carlxwj/orbit-rust) · [Télécharger](https://github.com/carlxwj/orbit-rust/releases/latest) · [Tests](https://github.com/carlxwj/orbit-rust/actions/workflows/verification.yml) · [Étude de cas d'Orbit 2.0 (PDF)](https://github.com/carlxwj/orbit-windows/blob/main/docs/ETUDE_DE_CAS_TECHNIQUE_ORBIT_2.pdf)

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

### [Moussa Toure : portfolio d'acteur et CMS](https://github.com/carlxwj/moussa-toure-portfolio-code)

Portfolio bilingue avec interface d'administration pour gérer les projets, expériences, galeries et contenus professionnels sans modifier le code.

- **Technologies :** React, TypeScript, Vite, Firebase, Cloudinary et Cloudflare.
- **Enjeux techniques :** expérience utilisateur, gestion de contenus, authentification, permissions et stockage de médias.
- **Confidentialité :** le dépôt public présente une édition de démonstration, sans les photos, le CV ni les données de production de l'acteur. Le dépôt original reste privé.

[Code public de démonstration](https://github.com/carlxwj/moussa-toure-portfolio-code) · [Site de l'acteur](https://moussatoure-actor.web.app/) · [Tests](https://github.com/carlxwj/moussa-toure-portfolio-code/actions/workflows/checks.yml) · [Étude de cas (PDF)](https://github.com/carlxwj/moussa-toure-portfolio-code/blob/main/docs/ETUDE_DE_CAS_TECHNIQUE_MOUSSA_TOURE.pdf)

### AIO Changer : écran de watercooler (code non publié)

Remplaçant léger du logiciel Thermalright pour l'écran LCD de mon watercooler, écrit en Rust. Les images sont converties une seule fois, puis envoyées en USB par un petit programme sans fenêtre. Sur mon PC, il utilise environ 1 % d'un cœur du processeur, contre 18 % pour le logiciel d'origine.

## Contributions open source

- **[Rustify](https://github.com/Davidonchik/rustify)**, lecteur de musique non officiel en Rust : [traduction française](https://github.com/Davidonchik/rustify/pull/61), intégrée au projet en décembre 2026. Une [deuxième proposition](https://github.com/Davidonchik/rustify/pull/67), dont la recherche dans les playlists, est en attente.

## Compétences

| Domaine | Outils et technologies |
| --- | --- |
| Frontend | JavaScript, TypeScript, React, HTML, CSS, Vite |
| Backend et données | Firebase Authentication, Cloud Firestore, Cloud Functions |
| Applications Windows | Rust, API Windows, egui, PowerShell, Electron, C#, USB |
| Outils de développement | Git, GitHub, Node.js, npm |
| Qualité | Tests automatisés, GitHub Actions, documentation, règles de sécurité |

## Parcours

Je prépare le baccalauréat général en candidat libre et je veux ensuite étudier l'informatique en France. En ce moment, je renforce l'algorithmique, Python, les structures de données et les mathématiques.

Je privilégie des réalisations dont je peux expliquer le fonctionnement, les choix techniques et les limites. Les dépôts publics présentent le code et la documentation disponibles ; ils ne constituent pas une garantie que chaque fonctionnalité a été validée en production.

<a id="english"></a>

<details>
<summary><strong>English</strong></summary>

I am Carlos da Costa, a self-taught developer based in France, preparing for university studies in computer science. I build web and Windows applications with a focus on architecture, data, testing, and user experience.

**Featured projects**

- **[Orbit](https://github.com/carlxwj/orbit-rust):** native Windows 11 app written in Rust. It shows live hardware data, reinstalls apps after a clean install, and changes 93 Windows settings with undo.
- **[Velora](https://github.com/carlxwj/velora):** native, unofficial Discord client for Windows, written in Rust. It is a modified version of RustCord, with a Liquid Glass theme, a new voice page and a French translation.
- **[Kortiz](https://github.com/carlxwj/kortiz):** multilingual shared-expense tracking and group coordination platform built with JavaScript and Firebase. It does not handle money transfers.
- **[Moussa Toure CMS](https://github.com/carlxwj/moussa-toure-portfolio-code):** bilingual actor portfolio with a custom content management interface. The public code contains demo data only; original media and production content remain private.
- **AIO Changer** (code not published): a lightweight Rust replacement for the software that drives my CPU cooler's LCD screen.

I also contributed the [French translation](https://github.com/Davidonchik/rustify/pull/61) of Rustify, merged in December 2026.

My next step is to strengthen my foundations in algorithms, Python, data structures, and mathematics before studying computer science in France.

</details>
