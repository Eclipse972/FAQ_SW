# Architecture applicative

## Principe général
- PHP/Slim gère le routage et la logique métier
- Twig génère le HTML, y compris le contenu des articles : **pas de pattern data-json**, le contenu est entièrement connu côté serveur
- JavaScript gère les comportements : navigation (surlignage de l'onglet et du menu actifs), aide contextuelle « spotlight », animations
- Pas de base de données pour le contenu : chaque article est un fichier `.html` dans `src/Vue/onglet/`

## Flux d'une requête
1. Requête utilisateur → `public/index.php` → Slim Router
2. Le contrôleur de l'onglet (`PieceControleur`, …) reçoit la requête
3. Il déclare ses liens connexes (`Lien::creer()`, `Lien::ajouterAideSW()`…)
4. Il appelle `renduPageOrdinaire($reponse, '{fichier}', Lien::obtenir())`
5. `OngletControleur` rend `11-article.html.twig`, qui `include` :
   - `onglet/menu-{onglet}.html` pour le menu
   - `onglet/{onglet}/{fichier}.html` pour le contenu
6. `gerer-navigation.js` lit l'URL et pose les identifiants d'état actif

## Responsabilités

### PHP/Slim (côté serveur)
- Déclaration explicite des routes dans `src/config/routes.php`
- Un contrôleur par onglet, plus la classe mère `OngletControleur`
- Construction de la liste des liens connexes
- Gestion des erreurs via `PageSpecialeControleur`

### Twig (côté serveur)
- Structure HTML de la page (`1-base.html.twig` : en-tête, onglets, `main`, pied de page)
- Inclusion du menu et du contenu de l'article
- Rendu conditionnel simple à l'intérieur des articles (ex. `113-volume-elementaire.html.twig` : `{% if par_revolution %}`)
- Les templates Twig servent les pages et les squelettes ; le texte des articles est dans des fichiers `.html` inclus, pas dans les templates

### JavaScript (côté client)
- Navigation : lecture de `window.location.pathname` pour déterminer onglet, menu et sous-menu actifs
- Aide contextuelle (spotlight) sur la page d'accueil
- Lecture des animations (Wink / `.mp4`)
- Aucune génération de contenu d'article

## Hiérarchie des contrôleurs
- `OngletControleur` : classe mère (propriété `$onglet`, `hydrate()`, `accueil()`, `renduPageOrdinaire()`)
- `AccueilControleur`, `PieceControleur`, `AssemblageControleur`, `MiseEnPlanControleur`, `AutreControleur` : un par onglet, `hydrate()` appelé dans le constructeur
- `PageSpecialeControleur` : pages hors onglets (erreurs 404 et 500)
