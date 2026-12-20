# ILEO

App Home Assistant pour synchroniser votre consommation d'eau ILEO avec le tableau de bord Énergie.

Elle récupère les relevés disponibles depuis votre espace client ILEO et les importe dans les statistiques longue durée de Home Assistant.

## Configuration

```yaml
username: votre-email@example.com
password: votre-mot-de-passe
start_date: "current_year"
sync_interval_hours: 4
mode: sync
meter_names: |
  1234567=Compteur principal
  7654321=Compteur secondaire
```

## Options

- `username` : adresse e-mail de votre compte ILEO.
- `password` : mot de passe de votre compte ILEO.
- `start_date` : première date à importer, au format `YYYY-MM-DD`, ou `current_year` pour utiliser le 1er janvier de l'année courante.
- `sync_interval_hours` : fréquence de synchronisation en heures, `4` par défaut.
- `mode` : `sync` pour importer les relevés. `reset` ne supprime rien pour l'instant.
- `meter_names` : optionnel, une ligne `id_compteur=nom affiché` pour personnaliser les noms des compteurs.

## Fonctionnement

Au démarrage, l'app synchronise immédiatement les données disponibles. Lors du premier import Recorder d'un compteur, elle reprend les relevés disponibles depuis `start_date`, crée une base de consommation à `0 L`, puis importe les consommations quotidiennes comme statistiques datées.

Ensuite, elle recommence selon la fréquence configurée avec un décalage stable entre 0 et 30 minutes afin d'éviter que toutes les installations appellent ILEO au même moment. Les synchronisations suivantes ne réimportent que les relevés plus récents que le dernier relevé déjà importé.

Dans la section eau du tableau de bord Énergie, sélectionnez la statistique Recorder `ileo:water_index` ou, pour plusieurs contrats, celle du compteur concerné, par exemple `ileo:water_index_1234567`.

## Plusieurs contrats

Si plusieurs contrats ILEO sont attachés au compte, l'app les détecte automatiquement et crée une statistique Recorder par contrat. Utilisez `meter_names` pour personnaliser les noms affichés.

Un compteur sans relevé depuis sa première synchronisation reçoit une statistique à `0 L`. Si un export est temporairement vide après un premier import, l'app conserve le cumul et reprend au dernier relevé importé lorsque les données reviennent.

## Notes

- Les données dépendent de ce que le portail ILEO expose dans son export.
- L'app n'est pas une intégration officielle ILEO.
- En cas de problème, consultez l'onglet `Journal` de l'app.
