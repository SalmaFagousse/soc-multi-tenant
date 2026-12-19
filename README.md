# SOC multi-tenant

Une plateforme de supervision de sécurité qui sert **plusieurs clients à la fois**, chacun avec ses propres données, et qui réagit automatiquement aux alertes.

## Le problème

Un SOC qui surveille plusieurs organisations doit garder leurs journaux séparés, tout en gardant une vue centrale pour analyser et répondre vite.

## Ce que j'ai mis en place

Collecte et centralisation des journaux avec **Wazuh**, **Kafka** et **Logstash**.

Stockage et recherche dans **OpenSearch**, tableaux de bord dans **Grafana**.

Réponse à incident automatisée : playbooks **Shuffle**, gestion des cas dans **TheHive**, analyse avec **Cortex**.

## Outils

`Wazuh` `OpenSearch` `Kafka` `Logstash` `Shuffle` `TheHive` `Cortex` `Grafana`

## Ce que j'ai appris

Une alerte seule ne sert à rien : ce qui compte, c'est ce qui se passe ensuite (qualifier, enrichir, répondre). Automatiser cette chaîne fait gagner un temps précieux à l'analyste.
