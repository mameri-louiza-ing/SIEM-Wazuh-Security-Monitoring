# SIEM Wazuh – Détection et gestion des incidents de sécurité

## Présentation du projet

Ce projet pluridisciplinaire consiste à mettre en place un système SIEM (Security Information and Event Management) basé sur la solution open source Wazuh, afin de centraliser les journaux, détecter les intrusions et gérer les incidents de sécurité.

- Niveau : 4ème année ingénieur informatique
- Spécialité : Réseaux
- Université : Université Mouloud Mammeri de Tizi-Ouzou
- Année universitaire : 2025/2026

## Objectifs du projet

- Centraliser les journaux des équipements et des systèmes.
- Superviser les événements de sécurité.
- Détecter les comportements suspects.
- Corréler les événements de sécurité.
- Générer et analyser les alertes.
- Améliorer la sécurité du système d'information.

## Technologies utilisées

| Technologie | Rôle |
|---|---|
| Wazuh | Supervision et détection des incidents de sécurité |
| Windows Server | Administration des services réseau |
| Active Directory | Gestion des utilisateurs et des authentifications |
| DNS | Résolution des noms de domaine |
| IIS | Hébergement des services web |
| pfSense | Filtrage et protection du réseau |
| Kali Linux | Simulation des attaques en laboratoire |
| Virtualisation | Mise en place de l'environnement expérimental |

## Architecture du système

L'architecture repose sur un environnement virtualisé permettant de centraliser les événements de sécurité et de superviser les différents équipements du réseau.

![Architecture du système](images/architecture.png)

## Fonctionnalités principales

- Collecte et centralisation des logs.
- Supervision des événements système et réseau.
- Configuration des règles de détection personnalisées.
- Détection des tentatives d'intrusion.
- Visualisation des alertes de sécurité.
- Analyse des incidents depuis le tableau de bord Wazuh.

## Réalisation et captures d'écran

### 1. Tableau de bord Wazuh

Le tableau de bord permet de visualiser les événements collectés et les alertes de sécurité générées.

![Tableau de bord Wazuh](images/wazuh-dashboard.png)

### 2. Centralisation des journaux

La collecte des journaux permet de regrouper les événements provenant des différents systèmes supervisés.

![Centralisation des logs](images/log-collection.png)

### 3. Règles de détection personnalisées

Les règles personnalisées permettent d'adapter la détection aux événements de sécurité étudiés.

![Règles personnalisées](images/custom-rules.png)

## Tests et validation

Les scénarios de sécurité sont réalisés dans un environnement de laboratoire contrôlé.

### 1. Détection d'une attaque par force brute

Identification des tentatives répétées d'authentification.

![Détection Brute Force](images/brute-force-detection.png)

### 2. Détection d'une attaque par déni de service

Analyse des événements associés aux tentatives de perturbation de la disponibilité des services.

![Détection DoS](images/dos-detection.png)

### 3. Détection d'une escalade de privilèges

Analyse des événements liés aux modifications suspectes des privilèges.

![Escalade de privilèges](images/privilege-escalation.png)

### 4. Détection d'un scan réseau

Identification des activités de reconnaissance réseau.

![Détection Scan réseau](images/network-scan-detection.png)

## Compétences développées

- Administration des systèmes et réseaux.
- Déploiement et configuration d'une solution SIEM.
- Sécurité des infrastructures informatiques.
- Virtualisation des environnements réseau.
- Analyse et corrélation des journaux.
- Configuration des règles de sécurité.
- Détection et analyse des incidents.
- Travail en équipe et documentation technique.

## Documentation

Le rapport présente les différentes étapes de conception, de configuration, de réalisation et de validation du projet.

[Consulter le rapport complet (PDF)](docs/Rapport_SIEM_Wazuh.pdf)

## Équipe du projet

Projet académique réalisé en groupe.

- MAMERI Louiza
- LOUNIS Tassadit
- HOCINE Zahia
- KADI Massilva

## Conclusion

Ce projet permet de mettre en pratique les connaissances acquises en administration réseau et en cybersécurité à travers le déploiement d'une solution SIEM.

Il illustre l'importance de la centralisation des journaux, de la supervision et de la détection des incidents dans la sécurisation des infrastructures informatiques.
