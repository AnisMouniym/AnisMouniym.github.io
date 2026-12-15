# **Anis Mouniym** — Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

🌐 **Site en ligne : [anismouniym.github.io](https://anismouniym.github.io/)**

Portfolio personnel d'**Anis Mouniym**, ingénieur diplômé de **Polytech Dijon (Promo 2025, option Sécurité et Qualité des Réseaux)** et administrateur système à l'**Université Bourgogne Europe** à Dijon. Le site présente ses compétences systèmes & réseaux, son parcours, ses projets personnels et son CV téléchargeable, dans une interface **glassmorphism épurée** : cartes en verre dépoli sur fond pastel dégradé.

## ✨ Contenu du site

### 👤 Présentation

- **Carte profil :** poste actuel, formation et chiffres clés (Cisco CCNA niveaux 1 à 4, TOEIC 925/990, Promo 2025).
- **CV téléchargeable :** bouton direct vers le PDF à jour hébergé dans le dépôt (`media/CV_MOUNIYM_Anis.pdf`).
- **Liens directs :** LinkedIn, GitHub et e-mail de contact.

### ⚙️ Compétences

Quatre domaines présentés en cartes :

- **Systèmes & virtualisation :** Windows Server, Active Directory / GPO, VMware vCenter, PowerShell.
- **Réseaux & sécurité :** Cisco CCNA, VLAN, pare-feu, Zabbix, Wazuh, VPN.
- **Déploiement & support :** MDT / WDS, WAPT, Jamf, Dell Wyse Management Suite, GLPI.
- **Développement & outils :** Python, C++ / Java, JavaScript, Git, Sage X3.

### 💼 Expérience

- **2026 — aujourd'hui :** Administrateur système, Université Bourgogne Europe (Dijon).
- **2025 :** IT Applications puis mission PMO, SOCLA (groupe Watts Water).
- **2024 :** IT Infrastructure & Réseaux, Ecofrost (Belgique).

### 🚀 Projets personnels

- **[Panier+](https://anismouniym.github.io/panier-plus-apk/www/) :** application Android de déclaration de panier repas en borne tactile hors-ligne (Capacitor, code PIN, export CSV) — démo en ligne depuis la carte du projet.
- **Home Assistant auto-hébergé :** domotique à domicile, AdGuard Home et accès distant sécurisé via Tailscale.
- **Boulder Dash :** version simplifiée du jeu, jouable dans le navigateur (dossier `Boulder Dash/`).
- **Morpion & IA imbattable :** tic-tac-toe en Java contre une IA imbattable.

## 🏗️ Architecture & choix techniques

Le site est volontairement **léger et sans dépendance** :

- **Une seule page :** tout tient dans `index.html` (HTML, CSS et JavaScript intégrés, aucun framework ni bibliothèque externe).
- **Glassmorphism :** cartes translucides avec `backdrop-filter` (flou + saturation), bordures lumineuses et halos colorés animés en arrière-plan.
- **Responsive :** mise en page adaptée mobile, tablette et desktop, navigation flottante en pilule de verre.
- **Animations douces :** apparition des sections au scroll via `IntersectionObserver`, respect de `prefers-reduced-motion`.
- **Accessibilité :** contraste vérifié, navigation au clavier, repli opaque si `backdrop-filter` n'est pas supporté.
- **Hébergement :** GitHub Pages, déploiement automatique à chaque commit sur la branche `main`.

## 📁 Structure du dépôt

```text
AnisMouniym.github.io/
├── index.html              # Page unique du portfolio (style + script intégrés)
├── README.md               # Ce fichier
├── media/
│   ├── CV_MOUNIYM_Anis.pdf # CV à jour, téléchargeable depuis le site
│   └── favicon.png         # Icône du site
├── Boulder Dash/           # Jeu Boulder Dash (HTML/CSS/JS), lié depuis les projets
├── Morpion/                # Ancien projet Morpion
└── tictactoe.html          # Ancienne page du Morpion
```

> Les dossiers `assets/`, `node_modules/` et les fichiers `style.css`, `package.json` datent de l'ancienne version du site et ne sont plus utilisés par la page actuelle.

## 🛠️ Modifier et publier

1. Éditer `index.html` (contenu, styles et script sont dans le même fichier).
2. Pour mettre à jour le CV, remplacer `media/CV_MOUNIYM_Anis.pdf` en gardant exactement le même nom.
3. Commit + push sur `main` : GitHub Pages republie le site automatiquement en une à deux minutes.
4. Pour tester en local, ouvrir simplement `index.html` dans un navigateur — aucun serveur ni build n'est nécessaire.

## 📬 Contact

- **E-mail :** [mouniym.anis@gmail.com](mailto:mouniym.anis@gmail.com)
- **LinkedIn :** [linkedin.com/in/anis-mouniym](https://www.linkedin.com/in/anis-mouniym-959183189/)
- **GitHub :** [github.com/AnisMouniym](https://github.com/AnisMouniym)
