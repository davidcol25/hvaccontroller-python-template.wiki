# Monitoring Grafana

## Data Source

Nous avons une data source qui est connecté à notre base de donnée SQL hosté sur [planetscale](planetscale.com)

La data source utilise le plugin MySQL et la connection est effectuée en utilisant un certificat CA

## Dashboard

Notre dashboard nommé `HVAC Dashboard` contient deux tableaux:
1. Température
2. Évènements

### Température

Ce tableau est un graphe avec la température sur l'axe des y et le temps sur l'axe des x, cela permet de voir la progression de la température avec le temps

### Évènements

Ce tableau est une liste ou chaque rangée est un évènements spécial (activation de l'AC ou du heater) ainsi que le temps ou l'évènement s'est passé