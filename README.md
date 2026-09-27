# Les 4 Pierres Précieuses

Un site web vitrine présentant les quatre pierres précieuses les plus réputées au monde (Diamant, Rubis, Saphir, Émeraude), leurs caractéristiques, leurs prix estimés ainsi que les boutiques emblématiques où les trouver.

## 📌 Sommaire
- [Présentation](#-présentation)
- [Fonctionnalités](#-fonctionnalités)
- [Structure du Projet](#-structure-du-projet)
- [Technologies Utilisées](#-technologies-utilisées)
- [Installation et Utilisation](#-installation-et-utilisation)
- [Auteur](#-auteur)

---

## 💎 Présentation

Ce projet est un site web statique multi-pages conçu en HTML5 et CSS3. Il guide l'utilisateur à travers la découverte des gemmes d'exception :
1. **Accueil** : Message de bienvenue et présentation globale.
2. **Pierres** : Présentation détaillée des 4 pierres (caractéristiques, rareté, exemples célèbres).
3. **Prix** : Facteurs influençant le coût par carat et tableaux comparatifs selon les critères de qualité.
4. **Boutique** : Répertoire de joailleries et maisons d'enchères de renommée mondiale (Graff, Leibish & Co, Cartier, Sotheby's).
5. **À propos** : Résumé du projet et formulaire d'évaluation pour recueillir les avis des visiteurs.

---

## ✨ Fonctionnalités

- **Navigation fluide** : Liens ancres internes (`#premier`, `#deuxième`, etc.) pour un accès rapide aux différentes sections.
- **Design visuel** : Arrière-plan fixe, effets de survol (*hover*) interactifs sur les images et les liens de navigation.
- **Tableaux explicatifs** : Structure claire pour la présentation des grilles tarifaires par gemme.
- **Formulaire de retours** : Formulaire interactif en page *À propos* permettant de collecter des avis et commentaires.

---

## 📁 Structure du Projet

```text
.
├── index.html                 # Page d'accueil
├── deco.css                   # Feuille de style pour la page d'accueil
├── les_images/                # Dossier contenant toutes les images du site
│   ├── Logo.jpg
│   ├── fond_4.jpg
│   └── ...
├── apropos/
│   ├── apropos.html           # Page À propos & Formulaire
│   └── apropos.css            # Styles pour la page À propos
├── boutique/
│   ├── boutique.html          # Page des boutiques emblématiques
│   └── boutique.css           # Styles pour la page Boutique
├── pierre/
│   ├── pierres.html           # Page de description des 4 pierres
│   └── pierres.css            # Styles pour la page Pierres
└── prix/
    ├── prix.html              # Page des estimations de prix
    └── prix.css               # Styles pour la page Prix
```

---

## 🛠️ Technologies Utilisées

- **HTML5** : Structuration sémantique (`<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<table>`, `<form>`).
- **CSS3** : Style personnalisé (Flexbox/Display inline-block, propriétés de survol `:hover`, animations CSS `transform/scale/rotate`, arrières-plans fixes).

---

## 🚀 Installation et Utilisation

1. Clonez ou téléchargez le dépôt sur votre machine :
   ```bash
   git clone <URL_DU_DEPOT>
   ```
2. Ouvrez le fichier `index.html` dans le navigateur de votre choix.

*Note : Assurez-vous que l'arborescence des dossiers et le répertoire `les_images/` sont conservés pour que les images et styles s'affichent correctement.*

---

## 👤 Auteur

- **Diamondra** - *Créateur du projet*
