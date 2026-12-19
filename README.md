# beginow

Un petit outil mobile pour suivre la qualité de tes journées.

Chaque jour, tu coches quelques critères (petit-déjeuner, lecture, sport, bien mangé, bien dormi…) et tu donnes une note de 1 à 10 à ta journée.

- **Aujourd'hui** : cocher les critères et noter la journée. Les flèches permettent de remplir un jour oublié.
- **Calendrier** : chaque jour va du rouge au vert selon les critères cochés, ou selon la note.
- **Évolution** : courbe de la note avec moyenne sur 7 jours, % de critères cochés, série en cours, et pour chaque critère la note moyenne quand il est fait ou non.
- **Réglages** : ajouter, renommer, réordonner ou supprimer des critères ; copier ou importer une sauvegarde.

## Installation sur le téléphone

Ouvre le site GitHub Pages sur ton téléphone, puis :

- **iPhone (Safari)** : Partager → « Sur l'écran d'accueil »
- **Android (Chrome)** : menu ⋮ → « Installer l'application » / « Ajouter à l'écran d'accueil »

L'app fonctionne ensuite hors ligne.

## Données

Tout est stocké dans le navigateur du téléphone (`localStorage`) : aucun compte, aucun serveur.
Pense à utiliser **Réglages → Copier mes données** de temps en temps pour garder une sauvegarde.

## Technique

Une seule page HTML sans dépendance ni étape de build :

- `index.html` : l'app (HTML, CSS, JS)
- `manifest.webmanifest` + `icons/` : installation sur l'écran d'accueil
- `sw.js` : service worker pour le mode hors ligne. Change `VERSION` dans ce fichier à chaque mise à jour du site.
