# Testing

## Test unitaires + code coverage

### Frontend

Puisque notre frontend est développé avec le framework Vuejs, il recommande l'utilisation du module bundler Vitejs. Nous nous sommes conformés à cette recommandation, de plus, il nous fournit un autre cadre pour l'exécution de tests appelé Vitest. C'est ce que nous avons utilisé pour nos tests unitaires, de composant et E2E. [ref](https://vuejs.org/guide/scaling-up/testing.html#recommendation)

Les fichiers qui ont été testé:
- page pour le choix d'activité
  - # 1 [Activité test](https://github.com/Rachiid007/TaalToolBox/tree/main/WEB/src/components/__tests__/activities)
- page pour "DragAndLearn"

- page pour "FlashCard"

### Backend

Nest.js préconfigure pour nous le framework JEST pour les test ...
[ref](https://docs.nestjs.com/fundamentals/testing#unit-testing)

### Tests d'intégration

### Tests End 2 End

Cypress

### Bilan (Qu'avez-vous réalisé comme tests ? Quand ? Comment ? De Quel type ? Que lest votre point de vue ? )
