# Format des données JSON

**Ce site n'utilise pas le pattern data-json** : le contenu des articles est entièrement connu côté serveur et rendu par Twig. Ce choix est assumé et le distingue de mes dossiers techniques.

Les seules données transmises par PHP à Twig sont des paramètres de rendu :
- `onglet` : nom de l'onglet (kebab-case), utilisé pour construire les chemins `include`
- `fichier` : nom du fichier de contenu, sans extension
- `liens_connexes` : tableau de `{texte, url}`
- variables propres à un gabarit (`titre`, `image_piece`, `par_revolution`… pour `113-volume-elementaire.html.twig`)

## Nomenclature des clés
- snake_case
- Clés explicites en français non accentué

## Validation
`renduPageOrdinaire()` remplace tout lien connexe mal formé par `['texte' => 'Erreur de lien', 'url' => '#']` au lieu de provoquer une erreur de rendu.
