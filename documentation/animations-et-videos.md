# Animations et vidéos

## Fichiers
- Vidéos et animations : `public/videos/`, format `.mp4`
- Un script par animation interactive : `public/JS/{nom}.js`
- Lecteur : `public/JS/winkPlayer.js` (+ `public/CSS/winkPlayer.css`), bibliothèque tierce

## Utilisation
Le gabarit `113-volume-elementaire.html.twig` reçoit dans son contexte les URL des animations (`url_animation_esquisse`, `url_animation_fonction`), sous forme de liens « Montre moi comment… ».

Les animations Wink conservent leur lecteur dédié : ne pas modifier `winkPlayer.js`, il est régénéré par l'outil d'export.

## Règles
- Un fichier `.mp4` par animation, nommé comme le script qui la pilote
- Pas de lecteur vidéo générique écrit pour le site : on garde le lecteur fourni avec l'outil
- Vérifier le poids des vidéos avant de les versionner (limite de 100 Mo par fichier sur GitHub)
