![header](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=140&section=header&text=SOC%20multi-tenant&fontSize=36&fontColor=ffffff&animation=fadeIn&fontAlignY=40)

![Wazuh](https://img.shields.io/badge/Wazuh-ff4fa3?style=flat-square) ![OpenSearch](https://img.shields.io/badge/OpenSearch-8b5cf6?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-ff4fa3?style=flat-square) ![Shuffle](https://img.shields.io/badge/Shuffle-8b5cf6?style=flat-square) ![TheHive](https://img.shields.io/badge/TheHive-ff4fa3?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-8b5cf6?style=flat-square)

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

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=80&section=footer)
