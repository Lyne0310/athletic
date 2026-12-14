# Lyne 360 (ex-ATHLETIC)

Carnet d'entraînement personnel (application web installable / PWA), interface rose, en français.

- **Accueil** : séance du jour, semaine (séances validées sur 5), records et objectifs (tractions, handstand).
- **Programme** : les 5 séances de la semaine et les 2 jours de récupération.
- **Séance** : saisie série par série, bouton « Reprendre » (charges de la dernière fois), minuteur de repos, notes, brouillon automatique.
- **Suivi** : historique détaillé et courbes de progression par exercice.
- **Nutrition** : journal par repas, base d'aliments perso, repas favoris, scan de code-barres et recherche Open Food Facts, objectifs calories et macros, eau, créatine.
- **Corps et bilan** : mesures (poids, masse grasse…) avec courbes, calendrier des séances, bilan automatique sur 4 semaines.
- **Réglages** : modification du programme dans l'appli, export / import de sauvegarde JSON, effacement des données.

Les données restent dans le navigateur du téléphone (`localStorage`, clé `athletic_pink_v2`). Pense à exporter régulièrement.

## Installation sur iPhone
Ouvrir le lien GitHub Pages dans Safari → Partager → « Sur l'écran d'accueil » → Ajouter.

Technologies : HTML, CSS, JavaScript (sans framework), service worker pour le hors-ligne.
