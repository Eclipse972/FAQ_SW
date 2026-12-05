# Créer un article

## Avant de commencer
- Savoir dans quel onglet et dans quel menu l'article se place : il doit déjà exister, ou il faut le créer (voir [menus d'un onglet](menus-d-un-onglet.md)).
- Choisir un nom en kebab-case, sans accent, en toutes lettres : ce nom devient l'URL et le nom du fichier.

## Étapes
1. **Contenu** : créer `src/Vue/onglet/{onglet}/{nom}.html`. C'est un fragment HTML, sans `<html>`, sans `<body>`, sans CSS : il est inclus dans `11-article.html.twig`. Commencer par un `<h1>`.
2. **Méthode** : dans le contrôleur de l'onglet, ajouter une méthode qui appelle `renduPageOrdinaire()`.
   Le plus simple est de copier une méthode voisine et d'adapter le nom du fichier.
3. **Liens connexes** (facultatif) : déclarer les liens avant l'appel au rendu (voir [liens connexes](liens-connexes.md)).
4. **Route** : dans `src/config/routes.php`, ajouter une ligne dans le groupe de l'onglet (ou dans le sous-groupe du menu).
5. **Menu** : ajouter le lien dans `src/Vue/onglet/menu-{onglet}.html`, sinon l'article est inaccessible par la navigation.
6. **Contrôle** : lancer `verifier-routes.conf`, puis publier sur le site de développement et vérifier le rendu, la navigation et les liens connexes.

## Exemple complet
Fichier `src/Vue/onglet/assemblage/coaxialite.html` :

```html
<h1>La contrainte coaxiale</h1>
<p>Elle aligne deux axes…</p>
```

Méthode dans `AssemblageControleur` :

```php
/**
 * Contrainte de coaxialité.
 *
 * @route /assemblage/contraintes/coaxialite
 */
public function coaxialite(Request $requete, Response $reponse): Response
{
	return $this->renduPageOrdinaire($reponse, 'coaxialite');
}
```

Route dans `src/config/routes.php` :

```php
$sous_groupe->get('/coaxialite', [AssemblageControleur::class, 'coaxialite']);
```

## Gabarit paramétré
Pour une page répétitive, utiliser un template Twig dédié à héritage : `113-volume-elementaire.html.twig` reçoit ses données (`titre`, `image_piece`, `par_revolution`…) et évite de dupliquer le texte des étapes.

## Ne pas oublier
- Le lien de menu
- La route
- Le nom de fichier identique au nom de méthode de rendu et au dernier segment d'URL
