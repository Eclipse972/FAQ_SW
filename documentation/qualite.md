# Qualité

## Tests
> [!todo] Tests
> Outils à définir.

## Sécurité
- Secrets et identifiants hors du dépôt : `*.conf` est ignoré par `.gitignore` (`maj-site.conf`, `src/config/jwt.conf`, `src/config/phpmailer.conf`)
- Aucune donnée utilisateur passée à `innerHTML`
- Liens sortants en `target="_blank" rel="noopener noreferrer"`

## Performance
- Twig sans cache en développement (`'cache' => false` dans `src/config/dependances.php`) : à activer en production
- Page de contact et authentification prévues, mais pas encore en place

## Référencement
- Le site ne dispose pas encore de moteur de recherche : `/accueil/rechercher-un-article` affiche un index statique de tous les articles, construit par `include` des menus d'onglets
