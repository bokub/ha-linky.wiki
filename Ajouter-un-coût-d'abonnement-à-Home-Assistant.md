Bien que la vocation de HA Linky soit **uniquement** de synchroniser des données d'énergie depuis Enedis, vous êtes nombreux à avoir à réclamé l'ajout d'un "coût d'abonnement" à mon add-on.

Je comprends l'envie d'avoir une idée du coût global votre électricité, mais **ce n'est pas à HA Linky de résoudre ce problème**.

Dans cette page, je vais vous montrer comment j'ai fait pour rajouter un abonnement à mon tableau de bord énergie en tant qu'entité séparée, en utilisant **uniquement des fonctionnalités natives** de Home Assistant

**N.B**: Il ne s'agit pas d'un tutoriel, mais d'un **exemple** de ce qu'il est possible de faire avec Home Assistant, utilisez-le comme inspiration pour créer vos propres solutions.

## Création d'entrées

1. J'ai créé un template de type "énergie" qui sortira une constante de **0 Wh** en continu

<img src="https://github.com/user-attachments/assets/f449b881-a127-4cea-bfa4-6e9b73295948" width="500"/>

<br/><br/>

2. J'ai créé une entrée de type "nombre" que je peux remplir à la main ou avec une automatisation

<img src="https://github.com/user-attachments/assets/d01f4b86-e821-4a9b-943a-bcf0a3d87648" width="500"/>

<br/><br/>

3. J'ai créé un template de type "solde" qui est égal au nombre juste au dessus

<img src="https://github.com/user-attachments/assets/f6a2f020-4de8-4978-96df-99d6edac7cc4" width="500"/>

<br/><br/>

J'ai donc 3 nouvelles entités:

![Image](https://github.com/user-attachments/assets/cc1e7184-bb8e-48f1-9598-a32eda35a03d)

<br/><br/>

## Configuration du tableau de bord

Dans mon tableau de bord énergie, j'ai rajouté une source d'énergie donc la valeur est mon premier template, et avec un coût lié à mon deuxième template

<img src="https://github.com/user-attachments/assets/182e1af9-7308-43f6-920f-bdbeac503dac" width="500"/>

<br/><br/>

## Automatisation

Il suffit ensuite d'incrémenter le nombre créé à l'étape 2, avec le bon montant, à l'aide d'une automatisation qui tourne quand vous voulez (tous les jours ou tous les mois)
Une fois l'heure courante écoulée, la différence de prix sera comptabilisée pour la journée et apparaîtra dans les statistiques

Par exemple: pour augmenter le coût de 19,81 € tous les 1er du mois à 2h du matin:

```yaml
triggers:
  - at: "00:02:00"
    trigger: time
conditions:
  - condition: template
    value_template: "{{ now().day == 1 }}"
actions:
  - action: input_number.set_value
    metadata: {}
    data:
      value: "{{ states('input_number.cout_abonnement') | float + 19.81 }}"
    target:
      entity_id: input_number.cout_abonnement
```

Autre exemple: pour augmenter le coût de 0,65 € tous les jours à 2h du matin:

```yaml
triggers:
  - at: "00:01:00"
    trigger: time
conditions: []
actions:
  - action: input_number.set_value
    metadata: {}
    data:
      value: "{{ states('input_number.cout_abonnement') | float + 0.65 }}"
    target:
      entity_id: input_number.cout_abonnement
```

## Résultat

![Image](https://github.com/user-attachments/assets/4f0092d5-bc13-4e93-9241-510cf06dbbea)


