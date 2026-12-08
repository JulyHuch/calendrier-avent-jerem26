# Le calendrier gourmand de Jeremy

Application web mobile (un seul fichier, `index.html`) pour noter 23 pâtisseries du
calendrier de l'Avent, conserver photos et notes, générer le classement final puis
jouer à retrouver le pâtissier de chaque pâtisserie.

## Installation sur iPhone

1. Ouvrir `index.html` dans Safari (hébergé en HTTPS ou ouvert en local).
2. Bouton « Partager » → « Sur l'écran d'accueil » pour l'installer comme application.
3Aucun serveur ni connexion n'est nécessaire : tout fonctionne hors ligne.

> IMPORTANT : ne pas utiliser la navigation privée, elle bloque IndexedDB.

## Fonctionnement

- **Calendrier** : 24 cases en grille de 4 colonnes. Les cases 1 à 23 ouvrent une
  fiche de dégustation ; la case 24 donne accès au classement final et au jeu.
- **Fiche de dégustation** : photo facultative (« Prendre une photo » avec
  `capture="environment"` pour l'appareil photo arrière, ou « Importer une photo »
  pour la photothèque), 5 critères en étoiles (5/5/5/2/3 = 20 points), total
  automatique.
- **Délai de 24 h** : le compte à rebours démarre à la **première ouverture** de la
  case et ne se réinitialise jamais (ni à minuit, ni à la réouverture). Passé ce
  délai, la fiche est verrouillée mais reste consultable.
- **Classement** : disponible quand les 23 fiches sont complétées ; classement sur
  le total /20 avec gestion des ex æquo (1er, 2e, 2e, 4e…). Le numéro de case
  d'origine ne change jamais.
- **Jeu des pâtissiers** : associer chaque pâtissier à sa case, par glisser-déposer
  (ordinateur) ou en touchant un nom puis une case (iPhone). Les quotas
  d'utilisations sont calculés automatiquement depuis la configuration ; un nom
  barré est épuisé. La validation est définitive : score et correction (dans
  l'ordre du classement, bonne réponse cherchée par numéro de case) sont
  conservés.
- **Sauvegarde** : tout est écrit immédiatement dans **IndexedDB** (notes,
  horodatages, photos en Blob, associations, score). Aucune remise à zéro
  automatique. Export/import complet en JSON (photos incluses) depuis la page
  d'accueil.

## Configuration des pâtissiers

Ouvrir `index.html` et remplir le bloc `configurationPatisseries` à la toute fin
du `<script>` :

```javascript
const configurationPatisseries = {
  1: "Pierre Hermé",
  2: "Pierre Hermé",
  3: "Cédric Grolet",
  ...
};
```

Un même nom peut apparaître 2 ou 3 fois : le quota d'utilisations est calculé
automatiquement.

## Tests de persistance effectués (harnais Node, 38 vérifications)

1. Ouverture d'une case → horodatage enregistré immédiatement.
2. Notes étoilées, total /20, dé-sélection en re-cliquant.
3. Photo stockée sous forme de Blob dans IndexedDB.
4. Case ouverte il y a 25 h → verrouillée ; compte à rebours recalculé depuis
   l'horodatage.
5. Classement avec ex æquo (1er, 2e, 2e, 4e).
6. Quotas calculés depuis la configuration, refus au-delà du quota, restitution
   après suppression d'une association.
7. Validation : score, correction dans l'ordre du classement, bonne réponse
   recherchée par numéro de case.
8. Redémarrage complet : notes, photo, horodatage, verrouillage, associations,
   score et résultats restaurés à l'identique.
9. Export JSON (photos en dataURL) puis import : photo restaurée en Blob, notes
   restaurées, données existantes non écrasées sans confirmation.
