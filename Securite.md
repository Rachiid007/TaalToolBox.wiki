# Sécurité

## Éléments à sécuriser

Dans notre projet, nous devons sécuriser les éléments suivants:

* 	**Frontend** : Cette partie contient l'aspect visuel du site et permet de récupérer et d'envoyer des données dynamiques du Backend. Il est important de noter que cette partie est directement accessible par l'utilisateur à travers une connexion internet et donc importante à sécuriser.

* 	**Backend** : Il s’agit de l’élément central de notre application, il contient le fonctionnement interne du site web, c'est-à-dire l'api, les contactes avec la DB, la gestion et l'envoi de données potentiellement sensibles, etc. Contrairement, au frontend, le code n'est pas accessible aux utilisateurs, c'est donc ici que l'on défini les permissions d'utilisations des endpoints et les méthodes de vérification et de sécurisation des inputs utilisateurs.

* 	**La base de données** : Elle contient toutes les données du site dont des informations sensibles (comptes utilisateurs, avancement de chaque élèves dans ses apprentissages, etc). De ce fait, il faut limiter son accès au maximum (accessible uniquement par le Backend et inaccessible via web) et limiter les actions possibles sur les données (ex : autorisation d'effacer des données ).

* **Le serveur** : Il héberge notre application et notre DB, il faut sécuriser les accès à distance et limiter l'exposition de ses services sur le web (ex : ne laisser que les ports nécessaires ouverts).

## Risques

1. **Frontend**

    **Cross Site Scripting** (**XSS**)
        Une attaque courante qui consiste à envoyer du contenus malicieux sur le site à l'aide des inputs disponibles en frontend.
        Impacte : vole de session utilisateur, remplacement d'une partie de l'interface, téléchargement de logiciels malveillants, redirection des utilisateurs vers le site du pirate, etc.

    **Cross Site Request Forgery** (**CSRF**)
        Une attaque qui consiste à fournir une fausse requête HTTP vers une action interne du site à un utilisateur connecté pour que celui-ci l'exécute avec ses permissions sans qu'il s'en rende compte.
        Impacte : Contournement des systèmes d'authentification, vol des données de l'utilisateurs, réalisation d'actions critiques (ex. virement de fond, suppression de données, etc.)

   **Drive-by Download**
        Une attaque qui consiste à faire télécharger automatiquement un malware à un utilisateur lorsqu'il consulte un site web compromis.
        Impacte : l'ordinateur de l'utilisateur sera infecté

2. **Backend**

    **Injection SQL**
        Une attaque qui consiste à injecter un morceau de requête non prévu dans une requêtes SQL en cours afin d'obtenir/modifier/injecter/supprimer des données.
        Impacte : Accès aux données de la base de données, données compromises, etc.

    **Brute Force**
        Une attaque qui consiste à essayer de se connecter à un utilisateur en tentant, de manière répéter, des combinaisons d'identifiants et de mot de passes.
        Impacte : Les données sont compromises et ouvre la porte à d'autre type d'attaque.

    **Mauvaise configuration CORS**
        Une mauvaise configuration CORS permet l'utilisation de l'API par des sites/personnes non autorisés.
        Impacte : Blocage de l'API à cause d'un trop grand nombre de requêtes, potentiel accès à des données sensibles

3. **La base de données**

    **Attaque par déni de service (DDOS)**
        Une attaque qui consiste à rendre indisponible un service en via plusieurs techniques différentes.
        Impacte : DB inaccessible, site web indisponible, gêne pour les utilisateurs, etc.

    **Exposition de la DB sur Internet**
        Si la DB est accessible via Internet, cela signifie que tout le monde peut tenter d'y accéder.
        Impacte : Accès aux données sensibles, Inaccessibilité de la DB

    **Données sensibles en claire**
        Toutes les données sensibles sont lisibles en claire
        Impacte : Utilisation de ces données à des fins malveillantes

4. **Le serveur**

    **Attaque par déni de service (DDOS)**
        Une attaque qui consiste à rendre indisponible un service en via plusieurs techniques différentes.
        Impacte : DB inaccessible, site web indisponible, gêne pour les utilisateurs, etc.

    **Attaque par man in the middle**
        Une attaque qui consiste à intercepter une communication entre 2 parties afin d'en récupérer les données
        Impacte : Accès à des données sensibles, empoisonnement DNS, déni de service, etc.



Tout ce qui est en lien avec la sécurité.

(Analyse de sécurité, quels sont les risques, les contre-mesures, quels éléments à sécuriser, code, serveur, logicielle, DB, autres…)

Résultat des analyses de sécurités avec des outils adéquats.

...
