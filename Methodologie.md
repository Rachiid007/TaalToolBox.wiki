### Quelles bonnes pratiques avez-vous décidé ensemble d'utiliser pour travailler ?

Nous avons créé un serveur Discord pour la communication au sein de l'équipe, nous échangeons des notes ainsi que des informations utiles au sein de l'équipe. Nous nous en servons également pour nos réunions.

Nous utilisons GitHub Projet en tant que gestionnaire des tâches car celui-ci est très ergonomique et permet à l'équipe de savoir directement qui est sur quelle tâche afin d'éviter que plusieurs membres font du travail redondant.

### Comment votre code est-il organisé ? Quel linter est utilisé ?
Nous essayons de respecter les meilleurs pratique/convention pour chaque Framework. Par exemple Vue.js recommande que les noms des composants soit au minimum de deux afin d'éviter une confrontation avec les element natifs du DOM préexistant ([source](https://vuejs.org/style-guide/rules-strongly-recommended.html#base-component-names)).

Nous utilisons ESLint en tant que Linter car il n'y a pas de comparaison il est de loin le meilleurs pour le JavaScript. Etant données que tous les membres de l'équipe utilise VScode comme IDE et comme ESLint propose une extention, si les conditions du Linter ne sont pas identique chez tous les members de l'équipe, ont risque d'avoir de mauvaise surprise. ESLint est souvent accompagné de Prettier car il permet de formatter le code lors de la sauvegarde.


### Comment votre git est-il utilisé ?
Avant d'injecter le code dans la branche "main", les membres doivent créer une "Pull Requests" et au minimum une autre personne doit la "review" afin de s'assurer que le code est compréhensif et maintenable dans le temps et aussi pour éviter les conflits.