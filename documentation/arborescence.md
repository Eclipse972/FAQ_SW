# Arborescence

```
/
├── public/                     # Racine web
│   ├── CSS/                    # Feuilles de style (une par contexte de page)
│   ├── JS/                     # Scripts JavaScript
│   ├── images/                 # Images globales du site (logo, icônes, captures)
│   ├── videos/                 # Animations au format .mp4
│   ├── index.php               # Point d'entrée de l'application
│   └── .htaccess
│
├── src/                        # Code source de l'application
│   ├── Controleur/             # Un contrôleur par onglet + OngletControleur (classe mère)
│   ├── Modele/                 # Logique métier (Lien)
│   ├── Vue/                    # Templates Twig globaux (numérotés)
│   │   └── onglet/             # Un dossier par onglet
│   │       └── {onglet}/       # Un fichier .html par article
│   └── config/                 # Configuration : routes, dépendances, fichiers .conf
│
├── documentation/              # Documentation locale du projet
│
├── old-site/                   # Ancien site conservé pour référence
│
├── vendor/                     # Dépendances Composer
│
├── composer.json
├── composer.lock
├── maj-site.conf               # Identifiants de déploiement (ignoré par git)
├── verifier-routes.conf        # Chemins utilisés par le script de vérification des routes
└── README.md
```
