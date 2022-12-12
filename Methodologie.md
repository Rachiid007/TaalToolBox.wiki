### Quelles bonnes pratiques avez-vous décidé ensemble d'utiliser pour travailler ?

Nous avons créé un serveur **Discord** qui permet de communiquer et d'échanger des notes et des informations utiles au sein de l'équipe. Nous l'utilisons également pour nos réunions.

Nous utilisons **GitHub Projet** en tant que gestionnaire des tâches car celui-ci est très ergonomique et permet à l'équipe de savoir directement qui est sur quelle tâche afin d'éviter que plusieurs membres font du travail redondant.

En termes de gestion du temps, nous utilisons **Clockify**, qui nous permet d'encoder le temps consacré à chaque tâche.

### Comment votre code est-il organisé ? Quel linter est utilisé ?

Nous nous efforçons de suivre les meilleures pratiques/conventions de chaque langage/framework. Par exemple, nous utilisons **Prettier** pour formater notre code JavaScript. Nous utilisons **ESLint** pour détecter les erreurs de syntaxe et les erreurs de programmation.

**TypeScript**

TypeScript c'est JavaScript avec une syntaxe pour les types. Il permet de détecter les erreurs plus tôt dans notre editeur qu'au cours de l'exécution. Dans le cadre d'un travail collaboratif, l'utilisation de Typescript est justifiée puisqu'elle permet à chacun de savoir ce que chaque variable, fonction, etc. peut contenir comme type.

**Vue.js**

Par exemple, Vue.js recommande d'avoir au moins deux mots pour les noms des composants afin d'éviter les conflits avec les éléments natifs du DOM. ([source](https://vuejs.org/style-guide/rules-strongly-recommended.html#base-component-names)). À titre d'exemple, nous respectons cette bonne pratique.

Nous utilisons ESLint comme Linter car sans comparaison c'est de loin le meilleur pour le JavaScript. Étant donné que tous les membres de l'équipe utilisent VScode comme IDE et qu'ESLint fournit une extension pour cet IDE, des événements inattendus peuvent se produire si tous les membres n'ont pas les mêmes paramètres.

Pour remédier au problème, nous avons créé un fichier `eslintrc.cjs`, il nous permettra de disposer de la même configuration. ESLint est fréquemment accompagné de Prettier, ce qui permet de formater le code lors de la sauvegarde. Tout cela à l'air d'être bien mais lorsqu'on utilise les deux en même temps, ont risque de rencontrer quelques erreurs car l'un essaye d'écraser la configuration de l'autre. Pour y remédier à ce problème, nous avons étendu la configuration d'ESLint pour qu'elle prenne en compte Prettier.

### Comment votre git est-il utilisé ?

Si nous travaillons tous sur la même branche, il y aura un conflit dès qu'un même fichier est modifié au même endroit par plus d'une personne. Pour éviter cela, nous avons créé une branche `main` qui contient le code stable et chaque membre travaille sur sa propre branche. Avant de `push` du code sur la branche `main`, les membres doivent créer une `Pull Requests` et au minimum une autre personne doit la `review` afin de s'assurer que le code est compréhensif et maintenable dans le temps. Il faut se dire que dès qu'on créer une `Pull Requests`, ce n'est plus notre code mais celui de l'équipe et qu'il doit être compréhensible par tous.

C'est M. Castiaux qui nous a conseillé de suivre cette méthode car selon son expérience c'est ce qui se fait le plus dans l'industrie.

Les messages de commits devront respecter la spécification des messages de [Commits Conventionnels 1.0.0](https://www.conventionalcommits.org/fr/v1.0.0/), cela nous permettra de comprendre plus aisément l'objectif de chaque commit avant de l'ouvrir et voir ce qu'il contient.

Pour être encore plus explicite, nous utilisons des Emoji pour nos messages de commits, ceux-ci proviennent essentiellement du site [gitmoji.dev](https://gitmoji.dev/).

Cela nous permet de savoir rapidement ce que contient le commit. Par exemple, si le commit contient une nouvelle fonctionnalité, nous utiliserons l'emoji ✨.
