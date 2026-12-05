# Conventions de nommage

Conserver l'anglais pour les mots-clés des langages (ex: function, class, fetchAll()), les méthodes des frameworks (ex: addRoute() de Slim), et les APIs/standards (ex: JSON, DOM).

Noms personnalisés : utiliser le français non accentué pour :
- Les variables, fonctions, classes et fichiers
- Les clés transmises aux templates et les données métier

Exemples en PHP :
- `$liens_connexes = Lien::obtenir();` // obtenir() reste en anglais, la variable est en français
- `class PieceControleur { ... }` // classe personnalisée en français

URL et noms de fichiers : pas de majuscule ni sigle mais des noms en toutes lettres en minuscules et kébab-case
- MEP -> mise-en-plan (*)
- MES -> mise-en-situation
- BP -> bouton-poussoir

(*) seule exception assumée : `public/images/MEP.png`, qui garde son ancien nom.

## Nom d'un onglet (`$onglet`)
Le nom de l'onglet est un nom en kebab-case qui sert trois fois de suite :
- de segment d'URL : `/mise-en-plan/...`
- de nom de dossier de contenu : `src/Vue/onglet/mise-en-plan/`
- de suffixe de fichier de menu : `src/Vue/onglet/menu-mise-en-plan.html`

Il est fixé une seule fois, dans le constructeur du contrôleur : `$this->hydrate('piece');`.

## Nom d'un fichier de contenu
Le fichier de contenu a le nom du dernier segment de l'URL, sans extension dans l'appel : `renduPageOrdinaire($reponse, 'cotation-intelligente')` → `src/Vue/onglet/piece/cotation-intelligente.html`.

Les noms doivent être lisibles.
