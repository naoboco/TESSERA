# TESSERA — Apprendre la mosaïque

Application éducative responsive consacrée à la mosaïque : techniques, matériaux, projets guidés, histoire, artistes, œuvres et inspirations.

## Publication avec GitHub Pages

1. Créez un nouveau dépôt GitHub, par exemple `tessera-mosaique`.
2. Importez **tout le contenu de ce dossier à la racine du dépôt**.
3. Ouvrez **Settings → Pages**.
4. Dans **Build and deployment**, choisissez **Deploy from a branch**.
5. Sélectionnez la branche **main** et le dossier **/(root)**.
6. Enregistrez. GitHub fournira ensuite l’adresse publique du site.

## Mise à jour

Remplacez `index.html` par la nouvelle version, puis validez le changement avec **Commit changes**. Si le site affiche encore une ancienne version, rechargez la page ou videz le cache de l’application installée.

## Installation sur téléphone

Une fois le site publié en HTTPS avec GitHub Pages :

- Android/Chrome : menu `⋮` → **Ajouter à l’écran d’accueil** ou **Installer l’application**.
- iPhone/Safari : bouton **Partager** → **Sur l’écran d’accueil**.

## Fichiers

- `index.html` : application complète.
- `manifest.webmanifest` : informations d’installation PWA.
- `sw.js` : fonctionnement hors ligne du cœur de l’application.
- `icons/` : icônes de l’application.

Les photographies historiques externes et les liens de vérification nécessitent une connexion Internet. Les illustrations générées intégrées au fichier restent disponibles hors ligne.

## Installation sur téléphone

Une fois le site publié sur GitHub Pages, un petit bouton **Installer l’app** apparaît lorsque l’installation est disponible. Il disparaît automatiquement dans l’application installée. Sur iPhone, le bouton explique les étapes Safari → Partager → Sur l’écran d’accueil.
