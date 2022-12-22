# Testing

## Test unitaires + code coverage

### Frontend

Puisque notre frontend est développé avec le framework Vuejs, il recommande l'utilisation du module bundler Vitejs. Nous nous sommes conformés à cette recommandation, de plus, il nous fournit un autre cadre pour l'exécution de tests appelé Vitest. C'est ce que nous avons utilisé pour nos tests unitaires, de composant et E2E. [ref](https://vuejs.org/guide/scaling-up/testing.html#recommendation)

On a décidé mocker nos tests pour simuler le comportement des fonctions:

#### Les fichiers qui ont été testé:
- Page pour le choix d'activité
  1. [Activité test](https://github.com/Rachiid007/TaalToolBox/tree/main/WEB/src/components/__tests__/activities)

- Page pour "DragAndLearn"
  1. [ButtonValidation](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/ButtonValidation.spec.ts)
  2. [MainCard](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/MainCard.spec.ts)
  3. [RemainingCard](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/RemainingCard.spec.ts)
- Formulaire pour ajouter les cartes
  1. [AddFormCard](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/add/AddCardForm.spec.ts)
  2. [LittleCard](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/add/LittleCard.spec.ts)
  3. [ListLittleCard](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/card/add/ListLittleCard.spec.ts)
- Page pour "FlashCard"
  1. [DragAndLearn](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/dragAndDrop/DragAndDrop.spec.ts)
  2. [DragAndLearnTeacher](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/dragAndDrop/DragAndDropTeacher.spec.ts)
  3. [DragAndLearnMobile](https://github.com/Rachiid007/TaalToolBox/blob/main/WEB/src/components/__tests__/dragAndDrop/DragAndDropMobile.spec.ts)

### Backend

Nest.js préconfigure pour nous le framework JEST pour les test ...
[ref](https://docs.nestjs.com/fundamentals/testing#unit-testing)

Nous avons décidé de tester uniquement les contrôleurs et pas les services car , dans notre cas, en testant un contrôleur on test aussi le service qui est lié.

#### Les Fichiers en backend qui ont été testé:
- [activity](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/activity)
- [answer](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/answer)
- [cards](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/cards)
- [cards_theme](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/cards_theme)
- [category](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/category)
- [drag_and_drop](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/drag_and_drop)
- [lang](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/lang)
- [learn_domain](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/learn_domain)
- [schoolclass](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/schoolclass)
- [user_response](https://github.com/Rachiid007/TaalToolBox/tree/main/BACKEND/src/user_response)

### Tests Coverage
![image](https://user-images.githubusercontent.com/71372488/207713928-de2ef19e-66a9-41e8-b861-8e6360b73cce.png)
![image](https://user-images.githubusercontent.com/71372488/207714030-7656488e-3f93-434b-b0d9-6c9643a6a0c8.png)
 
### Tests End 2 End

En frontend, nous avons utilisés Cypress.
Voiçi un résultat avec des tests qui passe ! Pour plus d'infos aller y à l'onglet [GitHub Action](https://github.com/Rachiid007/TaalToolBox/actions)
![image](https://user-images.githubusercontent.com/91373823/209223117-df4c12db-0983-44ce-a8f0-1d2910b24878.png) !



Pour les tests End2End, on a utilisé "Jest" pour intégrer les tests sur tout le service du Back-end et la base de donnée.

#### Tests pour le service BACKEND et DB:
- [app.e2e-spec.ts](https://github.com/Rachiid007/TaalToolBox/blob/main/BACKEND/test/app.e2e-spec.ts)
- [jest-e2e.json](https://github.com/Rachiid007/TaalToolBox/blob/main/BACKEND/test/jest-e2e.json)
### Bilan (Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )

On a réalisé les tests 2 types de tests:

#### Test unitaire:
- Pour le FrontEnd, on a utilisé: ViTest [lien](https://vitest.dev/api/)
- Pour le BackEnd , on a utilisé: Jest [lien](https://docs.nestjs.com/fundamentals/testing)
#### Test End2End:
- Pour les tests e2e, on a utilisé: Jest [lien](https://docs.nestjs.com/fundamentals/testing) 
