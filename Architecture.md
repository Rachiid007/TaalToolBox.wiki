# Architecture

### Expliquer comment votre projet est construit (ajouter des points si utile).

![architecture-taaltoolboxApp](https://user-images.githubusercontent.com/91373823/209206946-0117c9c2-03a0-4ae8-8512-83e4c127ffe4.png)


### Structure de fichiers
```
TaalToolBox-App
├─ README.md
├─ BACKEND
│  ├─ package.json
│  └─
├─ MOBILE
│  ├─ package.json
│  └─
└─ WEB
   ├─ package.json
   └─
```

### Expliquer comment votre application est structurée

![](https://github.com/Rachiid007/projet-integration/blob/userLogin/architecture%20projet%20integration.png)
Notre application est découpée en 02 grandes parties. 
1. Une partie frontend via laquelle l'utilisateur pourra interagir avec l'application
2. Une partie backend qui elle même est divisée en deux sous parties

     * L'API qui fournira toutes les routes vers les ressources dont disposent l'application.
     * Base de données permettant de stocker les informations. Elle communiquera avec notre API via un ORM qui dans notre cas sera [TypeORM](https://typeorm.io/)

###  Expliquer comment votre DB est conçue

Nous avons utilisé une base de données relationnelle (via PostgreSQL).

**Diagrammes**

![image](https://user-images.githubusercontent.com/71373221/197393147-1dea998f-08b2-4fd8-b9db-bbe1ca297ce3.png)

Ce diagramme décrit toutes les tables que contient notre DB ainsi que leurs relations (Clé étrangères, …). Il décrit également les champs de chacune de ces tables. Voici une description de chacune de ces tables : 

**Role** contient la liste des rôles des utilisateurs: Elève, Enseignant, Administrateur, Créateur

**Users** permet de stocker tous les utilisateurs de l'application. Le champs langue permet de définir la langue des utilisateurs, chaque élève appartiendra à une et une seule école (table **school**) et une et une seule classe (table **schoolclass**).

**Lang** contient la liste des langues.

**Catogory** contient les catégories de vocabulaire: mot, verbe ou phrase... 

**Activity** contient la liste des activités disponible sur l'application (Flashcard, glisser-déposer...)

**Learn_domain** contient la liste des domaines d'apprentissage.

**Cards** contient la liste des cartes des jeux, une carte appartient à une et une seule activités, un et un seul domaine d'apprentissage et une et une seule catégorie.

**User_response** contient la liste des réponses des utilisateurs avec les dates des réponses.

**Progress** contient la progression des élèves.

**Reward** contient la liste des accomplissements.

**Answer** contient la liste des choix des réponses possible par l'utilisateur ainsi que leurs poids.

**Proficiency** contient le poids du niveau de maîtrise de l'élève.
 
 
### Présentation des APIs

**Outils**

Nous avons créé une interface utilisateur avec Swagger qui sert de documentation API interactive pour notre projet.


**Documentation**

La documentation des APIs est accessible via l'URL suivante :
[Documentation APIs](http://localhost:3000/api)

**Choix de nommage**

Les endpoints ont pour but de respecter les principes REST et sont séparés en différentes catégories sur base du type de la ressource : card, user, role, answer... 

**Liste des APIs implémentées:**


![image](https://user-images.githubusercontent.com/71373221/197393926-331bfeeb-ab2f-49da-89ed-5cf3aeaf5794.png)


### Expliquer tout fonctionnement intéressant au sein de votre projet …

En ce qui concerne l'utilisation de git, nous créons une branche pour chaque fonctionnalité à implémenter et une fois la fonctionnalité terminée, nous la fusionnons a la branche principale (main).



### Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)
Pour avoir accès a la db, nous disposons d'un docker compose qui peut du coup etre run avec la commande suivante
``docker compose up -d ``. Cette commande créera un conteneur qui prendra comme image l’image de Postgre, et dans lequel sera stocker notre DB. Les variables d’environnement sont contenu dans un fichier .env. Attention, ce fichier n’est pas hébergé sur le repository github et doit donc être créer dans le dossier BACKEND. Vous pourrez y décrire toutes les variables d’environnement.

### Ne pas oublier de fournir les SCHEMAS utiles. (DB, UML, électronique, réseau, ..)
