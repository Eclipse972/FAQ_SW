# Liens connexes

Le bloc « Liens connexes » à droite d'un article est rempli par la classe statique `FaqSolidworks\Modele\Lien`, une seule liste par requête.

## Usage

```php
Lien::creer();                                     // obligatoire avant tout ajout
Lien::ajouterAideSW("Barre d'outils Esquisse", 'r_sketch_toolbar');
Lien::ajouter('Site officiel', 'https://example.com');

return $this->renduPageOrdinaire($reponse, 'barre-doutils', Lien::obtenir());
```

- `creer()` : réinitialise la liste
- `ajouter($texte, $url)` : ajoute un lien
- `ajouterAideSW($texte, $page)` : construit l'URL de l'aide SolidWorks en ligne (année 2021) à partir du seul nom de page
- `obtenir()` : renvoie la liste, dans l'ordre d'ajout
- `estVide()` : teste si la liste est vide

## Dans le template
`11-article.html.twig` affiche `Aucun lien connexe` si la liste est vide.

## Robustesse
`renduPageOrdinaire()` remplace tout élément mal formé par `['texte' => 'Erreur de lien', 'url' => '#']`.

## À ne pas faire
- Oublier `Lien::creer()` : les liens de l'article précédent seraient conservés
- Mettre du contenu propre à l'article dans le lien : les liens sont un complément externe, pas le corps du texte
