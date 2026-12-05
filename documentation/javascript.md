# JavaScript

## Principes
- Vanilla JS uniquement (ES6+)
- Code organisé par responsabilité, un fichier par comportement
- Pas de minification pour conserver un code lisible

## Fichiers actuels
| Fichier | Rôle |
|---|---|
| `gerer-navigation.js` | surlignage de l'onglet, du menu et du sous-menu actifs d'après l'URL |
| `gerer-spotlight.js` | aide contextuelle : clic sur un mot `.mot-spotlight` → mise en évidence de la zone (table `ZONES` : `onglets`, `menu`, `section-article`, `aside-connexes`) |
| `planDesquisse.js`, `esquisseCylindreExtrusion.js`, `fonctionCylindreExtrusion.js` | interactions liées aux animations d'articles |
| `winkPlayer.js` | lecteur des animations Wink, bibliothèque tierce à ne pas modifier |

## Règles d'usage
- Aucune génération de contenu d'article en JS : le texte vient de Twig
- Pas de construction de HTML par concaténation de chaînes
- Injection de texte via `textContent` (jamais `innerHTML` avec des données utilisateur)
- Événements via `addEventListener()`
- Classes CSS via `classList`

## Manipulation du DOM
- Sélecteurs précis et `:scope >` pour ne pas déborder sur les sous-niveaux (`#onglets > ul > li`, `#menu > ul > li`)
- État actif porté par un identifiant (`onglet-actif`, `menu-actif`, `sous-menu-actif`), stylé en CSS
- Ouverture d'un sous-menu par `style.display = 'block'`

## Performance
- Pas de manipulation DOM dans des boucles si évitable
- Scripts chargés par bloc `{% block scripts %}` dans le template concerné : `gerer-navigation.js` pour tout article, `gerer-spotlight.js` seulement pour l'accueil
