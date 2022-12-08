# Technologies
## Frontend
### ETUDE COMPARATIVE
**1. React Js**

React est une bibliothèque JavaScript libre développée par Facebook depuis 2013. Le but principal de cette bibliothèque est de faciliter la création d'application web monopage, via la création de composants dépendant d'un état et générant une page HTML à chaque changement d'état.

Avantages:

La performance à la portée de l’utilisateur, de façon générale et notamment pour les pages ayant un grand contenu dynamique, React rend l’application plus réactive et plus rapide. Dans la mesure où les composants sont écrits en JavaScript plutôt que sous la forme de gabarits, vous pouvez facilement utiliser des données complexes dans vos applications et garder l’état hors du DOM. La page est rafraichie à chaque changement langage simple, (libre car n'imposant aucune bibliothèque spécifique pour la data) une grosse communauté derrière en cas d'aide.

Inconvénients:

Très peu de documentation officielle, malgré la légèreté de la syntaxe, React JS requiert une connaissance approfondie pour intégrer l’interface utilisateur au framework MVC.

**2. Angular**

Angular est un framework basé sur TypeScript pour le développement d'applications Web frontales conçues par les employés de Google et auxquelles de nombreux développeurs du monde entier ont largement contribué. Il s'agit d'un framework d'applications monopage (SPA), ce qui signifie qu'Angular peut créer des applications Web monopages ou des applications SPA et est principalement utilisé à cette fin.

Avantages:

* Modèle MVC qui permet de structurer l'application
* il offre une liaison bidirectionnelle pour l'affichage instantané des mises à jour
* la disponibilité d'outils permettant de gagner du temps

Inconvénients:
* l'ensemble des outils intégrés réduit la flexibilité dans la création d'une application
* l'utilisation de tout son potentiel nécessite un apprentissage approfondi

**3. Vue Js**

Vue Js est décrit comme « un framework progressif pour la création d’interfaces utilisateur ». Ce qui différencie ce framework des autres frameworks de développement web [JavaScript](https://mobiskill.fr/emploi/developpeur-javascript/) est que son architecture est conçue pour être adaptable de manière incrémentielle.

Avantages:
* flexibilité
* Integration simple
* Architecture de communication bidirectionnelle
* Approche simple
* Petite taille
* Documentation très fournie

Inconvenients:

* Manque de plugins
* Petite communauté
* Manque d'évolutivité

### JUSTIFICATION DES CHOIX DE TECHNOLOGIES

Apres avoir parcouru toutes les technologies listées plus haut, il en ressort qu'elles se valent toutes et sont tout a fait aptes à mener à bien ce projet. Ceci dit pour des raisons pédagogiques, nous avons décidé d'un commun d'accord de travailler avec Vue.js .








## Mobile

### ETUDE COMPARATIVE
**1. Flutter**

Flutter est un système développé par Google permettant de concevoir des applications multiplateformes pour Android, iOS ou encore Web. Il utilise un langage programmation créé par Google : le Dart. C’est un langage de programmation orientée objet comme Swift ou Kotlin.

Avantages:
* Reduction des coùts

Flutter est une bonne solution si vous souhaitez réduire les coûts de développement de votre application mobile. En effet, au lieu d’effectuer deux développements natifs en parallèle, développer une application mobile en Flutter permet de réduire le temps de développement. Il convient cependant de bien évaluer la pertinence de ce choix en amont sur la base de plusieurs critères.

* Performances

Flutter se démarque de ses concurrents (React Native, NativeScript, IOnic) par ses performances.

Inconvenients:

* Flutter est jeune, donc ne possède pas une grosse communauté.
[source](https://www.appstud.com/fr/blog-flutter-avantages-inconvenients/)


**2. React Native**

React Native est un Framework d'applications mobiles open source crée par Facebook. il est utilisé pour développer des application pour Android, IOS et UWP en permettant aux développeurs d'utiliser React avec les fonctionnalités natives de ces plateformes

Avantages:

* Développement rentable

Plutôt que de créer deux applications différentes pour Android et iOS, le développeur peut déployer le même code pour les deux plateformes. Cela signifie qu’il faut réduire les coûts de développement d’environ 50 %. Cette fonctionnalité rend également les applications React Native moins coûteuses à entretenir.


* Utilise Javascript

Selon le site web Statista, JavaScript est le langage de programmation le plus utilisé dans le monde. Selon une étude de Statista, 68% des développeurs écrivent du JavaScript. Cela permet aux développeurs JavaScript d’utiliser facilement React Native puisque le framework est écrit en JavaScript.

* Avantage de l'Open-Source

Étant donné que React Native est une plateforme open source sous licence du MIT, elle permet aux développeurs d’accéder gratuitement aux bibliothèques et frameworks d’utilisation.  Il impose quelques restrictions à la réutilisation des logiciels, mais offre également une protection juridique aux développeurs. 

Inconvénients
* La gestion de la mémoire n'est pas optimale

React Native crée des applications avec d’excellentes fonctionnalités. Cependant, React Native n’est peut-être pas la meilleure plateforme pour créer des applications qui gèrent efficacement les ressources matérielles.

* Problèmes  liés à l'appareil

Comme les codes React Native ne sont pas générés en interne, il peut devenir compliqué de résoudre les problèmes spécifiques à un appareil. De telles problèmes entraînent des défis compliqués sans qu’il soit possible de les résoudre. 

* Défis de sécurité liés a Javascript

[source](https://blog.back4app.com/fr/react-native-avantages-et-inconvenients/)

### JUSTIFICATION DES CHOIX DE TECHNOLOGIES

Nous avons décidé d'utiliser flutter pour deux raisons.  Premièrement son caractère innovant et deuxième pour des raisons pédagogiques 

ERRATUM: Nous n'avons finalement pas utilisé Flutter comme prévu par manque de temps. Nous avons donc décidé de faire du responsive pour la page web.
Il faut préciser que certaine page ne sont pas responsive car ce sont des pages Administrateurs ou Créateur ([Voir roles pour détails](https://github.com/Rachiid007/projet-integration/wiki/Backlog)) et ne sont pas sensé être utilisé sur un téléphone. 

Pour cela nous allons donc utiliser des outils CSS pour adapter le "laylout" de la page en fonction de la largeur de l'écran. Notamment les "Media Queries".

## Backend

**1. Symfony : **

Puissant framework PHP, il offre une grande flexibilité.

* une grande communauté derrière, de la documentation forum etc..

* Facile pour les tests et débogage, grâce a un outil de Symfony qui apporte toutes les informations nécessaires, avec des détails précis.

* Bonne sécurité

* Symfony répond parfaitement pour la création d'un site, utilisation des webservices, API
à faire comparatif

**2.  Django : **

Django est un framework open-source pour les applications Web backend basé sur Python - l'un des meilleurs langages de développement Web. Ses principaux objectifs sont la simplicité, la flexibilité, la fiabilité et l'évolutivité. Django a son propre système de dénomination pour toutes les fonctions.

#### Avantages :

* Grosse communauté
* Permet le développement d'un site web orienté web très rapidement
* Prend en charge le modèle MVC
* Très bonne sécurité
* Administration de MySQL

#### Inconvénients:

* Un processus n'a pas la capacité de gérer plusieurs requêtes simultanément
* Pas de convention

**3. Node js **

NodeJS est un environnement d'exécution permettant d'utiliser le JavaScript côté serveur.
NodeJS a connu une croissance rapide au cours des dernières années. Cela est dû à la vaste liste de fonctionnalités qu’il offre :

- Facile: NodeJS est assez facile à prendre en main. C’est un choix incontournable pour les débutants en développement web. Grâce à de nombreux tutoriels et à une vaste communauté, il est très facile de se lancer.

- Évolutif: Il offre une grande évolutivité aux applications. Node.js, étant single-thread, est capable de gérer un grand nombre de connexions simultanées avec un débit élevé.

- Backend solide: Node.js est écrit en C et C++, ce qui le rend rapide et ajoute des fonctionnalités comme le support réseau.

- Multi-plateforme: La prise en charge multi-plateforme vous permet de créer des sites web SaaS (Software as a Service), des applications de bureau et même des applications mobiles, le tout en utilisant Node.js.

- Maintenable: Node.js est un choix facile pour les développeurs, car le frontend et le backend peuvent être gérés avec JavaScript comme un seul langage.

- Grace à son modèle non bloquant, il permet plusieurs requêtes en parallèles (asynchrone).

**4.  Nest JS**

Nest (NestJS) est un cadre permettant de créer des applications côté serveur [Node.js](https://nodejs.org/) efficaces et évolutives . Il utilise JavaScript progressif, est construit avec et prend entièrement en charge [TypeScript](http://www.typescriptlang.org/) (tout en permettant aux développeurs de coder en JavaScript pur) et combine des éléments de POO (programmation orientée objet), FP (programmation fonctionnelle) et FRP (programmation réactive fonctionnelle).

### JUSTIFICATION DES CHOIX DE TECHNOLOGIES

Encore une fois notre choix a surtout été motivé par des raisons pédagogiques. Nous avons donc choisi le duo Node JS + Nest js pour notre backend

## Base de données

1. Maria DB
MariaDB, un nouveau logiciel créé à partir du code source de MySQL est l’un des systèmes de gestion de bases de données relationnelles SQL (Structured Query Language) open-source les plus populaires, conçu par les développeurs originaux de MySQL. Il est conçu pour la rapidité, la fiabilité et la facilité d’utilisation.

Avantages:
* Mises à jour fréquentes        
 
Inconvénients
* Certaines fonctionnalités qui ne sont disponibles que dans l’édition MySQL Enterprise sont absentes de MariaDB
* MariaDB est rétrocompatible, ce qui signifie que sa dernière version est compatible avec les anciennes versions.

2. MySql

Le système MySQL est très similaire à MariaDB, c'est à dire un système de base de données relationnel utilisant le langage SQL afin d'ajouter, modifier et supprimer des données. Il est distribué sous la licence GLP et sous une licence propriétaire.

Avantages:

* Base de données relationnelle 
* MySQL offre une excellente compatibilité.
* Multi-plateforme ( Windows, Mac, Linux, etc ...)
Inconvenients:
* MySQL n’est pas adapté à la gestion des données de grande taille

3. PostgreSql

PostgreSQL est un système de gestion de data base open-source. L’outil assure une excellente compatibilité avec SQL pour une requête relationnelle, mais aussi avec JSON pour une requête non relationnelle.

Avantages
* Une communauté active et diversifiée
* La recherche en texte intégral
* Le traitement rapide des données

Inconvénients
* Des méthodes parfois complexes
* Ce n’est pas le système le plus rapide

4. MongoDB
MongoDB est un système de base de donnée orienté objet, dynamique, stable, scalable et sans SQL. Les objets sont stockés sous format JSON dans des documents séparés. Au lieu de stocker les données sous format de tables avec des valeurs, on utilise une hierarchie et un système d’objet JSON pour créer un système plus adaptatif.

Avantages:
* Peut gérer des systèmes de données complexes. 
* Un système de gestion en JSON 
* Excellente performances

###  Justification des choix de technologies
Etant donnée que dans notre application nous possédons plusieurs tables qui sont toutes liées entre elles, nous avons décidé de partir sur un sgbd relationnelle qui ici sera PostgreSql car premièrement il possède une documentation plus fournie que tous les autres, ce qui est un reel avantage dans l'apprentissage de ce dernier, deuxièmement Tout ce qui est lié aux requêtes est meilleur avec PostgreSQL car il dispose d’un planificateur de requêtes sophistiqué et d’un optimiseur de requêtes.







