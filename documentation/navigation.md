# Navigation et URLs

## Structure d'URL
`/{onglet}/{menu}/{sous-menu}` — 3 niveaux au maximum.

- **Onglet** (niveau 1) : `accueil`, `piece`, `assemblage`, `mise-en-plan`, `autre`
- **Menu** (niveau 2) : une catégorie de l'onglet, par exemple `/piece/fonctions`
- **Sous-menu** (niveau 3) : un article, par exemple `/piece/fonctions/extrusion`

`/` redirige en **301** vers `/accueil`.

## Correspondance avec le code
| Élément | Contrôleur | Méthode | Route |
|---|---|---|---|
| `/piece` | `PieceControleur` | `accueil` (héritée) | `$app->get('/piece', …)` |
| `/piece/fonctions` | `PieceControleur` | `fonctions` | `$groupe->get('/fonctions', …)` |
| `/piece/fonctions/extrusion` | `PieceControleur` | `extrusion` | groupe imbriqué `/fonctions` |

Les routes sont déclarées explicitement dans `src/config/routes.php`, avec un `$app->group()` par onglet et des groupes imbriqués pour les sous-menus.

## Surlignage de l'état actif
Géré entièrement côté JavaScript (`public/JS/gerer-navigation.js`), sans aucune donnée PHP :
- découpage de `window.location.pathname` en segments
- comparaison des `href` du menu avec ces segments
- pose des identifiants `onglet-actif`, `menu-actif`, `sous-menu-actif`
- ouverture du sous-menu de la catégorie active

Aucun article ne reçoit d'indication « je suis actif » : c'est l'URL qui fait foi.
Le script est chargé par `11-article.html.twig`.

## Vérification des routes
`verifier-routes.conf` indique au script de contrôle les deux chemins à croiser :
`src/config/routes.php` et `src/Controleur`.

> [!todo] Faux positifs
> Une route servie par une méthode héritée de `OngletControleur` (les pages d'accueil d'onglet) est signalée à tort comme manquante dans le contrôleur de l'onglet.
