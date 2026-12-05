# Pratiques de code

- Une fonction ou méthode ne doit pas dépasser 30 lignes
- 1 classe = 1 responsabilité
- Une fonction/méthode ne fait qu'une seule chose
- En PHP : utiliser les namespaces et l'autoloading (`FaqSolidworks\`)
- `declare(strict_types=1);` en tête des fichiers de configuration et des classes récentes
- Le nom d'une variable ou constante doit être explicite

## Factorisation par héritage
Tout ce qui est commun aux onglets est dans `OngletControleur`. Une méthode d'article se limite en général à :

```php
public function appuiPlan(Request $requete, Response $reponse): Response
{
	return $this->renduPageOrdinaire($reponse, 'appui-plan');
}
```

## Docblock obligatoire
Chaque méthode publique d'un contrôleur porte son nom, sa route et sa signature :

```php
/**
 * Contrainte d'appui plan.
 *
 * @route /assemblage/contraintes/appui-plan
 *
 * @param Request $requete
 * @param Response $reponse
 * @return Response
 */
```

## Travail sur les fichiers
- Dry-run systématique avant toute édition de fichier
- VSCodium pour la recherche globale dans la codebase
