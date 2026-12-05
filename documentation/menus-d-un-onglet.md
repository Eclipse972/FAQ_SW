# Menus d'un onglet

Chaque onglet a un fichier de menu : `src/Vue/onglet/menu-{onglet}.html`. C'est un fragment `<ul>` à deux niveaux.

## Structure

```html
<ul>
    <li><a href="/piece/fonctions">Les fonctions</a>
        <ul>
            <li><a href="/piece/fonctions/extrusion">Extrusion</a></li>
            <li><a href="/piece/fonctions/revolution">Révolution</a></li>
        </ul>
    </li>
</ul>
```

Le niveau 1 correspond aux menus (niveau 2 de l'URL), le niveau 2 aux articles (niveau 3 de l'URL).

## Règles
- Les `href` doivent correspondre exactement aux routes déclarées, sinon le surlignage de l'état actif ne fonctionne pas
- Pas d'identifiant ni de classe dans ce fichier : les états actifs sont posés par `gerer-navigation.js`
- Un article sans entrée de menu reste accessible par URL directe, mais invisible pour l'élève

## Où le menu est-il utilisé ?
- Dans `11-article.html.twig`, pour tous les articles : `{% include "onglet/menu-" ~ onglet ~ ".html" %}`
- Dans `111-liste-articles.html.twig`, une fois par onglet, pour construire l'index de tous les articles

Attention : un menu est donc inclus deux fois dans des contextes différents, il ne doit contenir aucun identifiant unique.
