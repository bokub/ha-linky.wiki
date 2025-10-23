La raison d'être de HA Linky a toujours été la synchronisation de données Enedis dans les [Statistiques](https://www.home-assistant.io/integrations/statistics/) de Home Assistant.

Les **statistiques** sont en effet parfaitement adaptées à cet usage, bien plus qu'une qu'une **entité** (un sensor par exemple): une statistique est une série de valeurs associées à des intervalles de temps, contrairement aux entités qui ont simplement une valeur **courante** et un historique de valeurs passées, sans notion d'intervalle.

Cependant, vous êtes nombreux ([#119](https://github.com/bokub/ha-linky/issues/119), [#128](https://github.com/bokub/ha-linky/issues/128), [#147](https://github.com/bokub/ha-linky/issues/147)...),  à me demander régulièrement une synchronisation entre données Enedis et diverses entités qui vous semblent pertinentes (consommation de la veille, consommation du mois en cours, consommation de la semaine dernière, etc...), mais qui sont spécifiques à vos usages personnels (afficher des cartes dans des dashboards, faire des calculs, vérifier des données).

Créer ou alimenter des entités et afficher des cartes **ne font pas partie** des objectifs de HA Linky, dont la responsabilité se limite à l'import de données brutes.

Cependant, si vous tenez absolument à synchroniser vos statistiques dans une entité, sachez qu'il est possible de le faire **vous-même** simplement, en utilisant **des fonctionnalités natives** de Home Assistant

**N.B**: Ceci n'est pas un tutoriel exhaustif, mais uniquement un **exemple** de ce qu'il est possible de faire avec Home Assistant. Utilisez-le comme une inspiration pour créer vos propres solutions.

____

Admettons que mon but soit de synchroniser ma **consommation de la veille** dans une entité

1. Je commence par créer une entrée de type "nombre" (`input_number`), que je pourrai remplir soit à la main, soit avec une automatisation

<img width="500" alt="2025-10-21_18-25" src="https://github.com/user-attachments/assets/d26e22f7-9297-4e18-ba11-bb08722b769f" />

<br/><br/>

2. Je crée une automatisation qui tournera tous les matins et qui fera la synchronisation

```yaml
alias: Stocker consommation d'hier dans une entité tous les matins

# Quand
triggers:
  - trigger: time
    at: "07:30:00" # Tous les matins à 07:30

# Et si (aucune condition)
conditions: []

# Alors faire
actions:

  # Action n°1: Je récupère les statistiques
  - action: recorder.get_statistics
    metadata: {}
    data:
      statistic_ids:
        - linky:1122334455 # Mon PRM
      # Début: hier à 00:00
      start_time: "{{ (now() - timedelta(hours=24)).replace(hour=0, minute=0, second=0, microsecond=0) }}"
      types:
        - change # Je récupère la variation
      period: day # Je groupe par jour
    response_variable: result # Je stocke le résultat dans une variable que j'appelle "result"

  # Action n°2: Je stocke mon résultat dans mon input_number
  - data:
      # Je prend le premier point [0], qui correspond à la variation sur un jour (hier)
      value: "{{ result.statistics['linky:1122334455'][0].change }}" 
    action: input_number.set_value
    target:
      entity_id: input_number.consommation_de_la_veille # Mon input_number
mode: single
```
<br/><br/>

3. Voilà, c'est fini, c'est aussi simple que ça

On peut voir sur ma courbe qu'à 7:30, la valeur est passée automatiquement à **8023 Wh**, soit environ **8 kWh**

<img width="400" alt="2025-10-22_14-55" src="https://github.com/user-attachments/assets/da275acc-a460-4428-ba7a-f1e9d8a3a90c" />
