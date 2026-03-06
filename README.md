# Dashboard Analyse des Ventes Commerciales

## Description du projet
Ce projet personnel a pour objectif de concevoir un tableau de bord décisionnel (Dashboard) complet sous **Power BI**, à partir de données transactionnelles brutes. L'enjeu est de transformer ces données en indicateurs clés de performance (KPI) pour piloter l'activité commerciale, identifier les tendances de ventes et optimiser la prise de décision.

## Stack Technique
* **Outil de BI** : Power BI Desktop
* **Nettoyage & ETL** : Power Query (Langage M)
* **Modélisation** : Schéma en étoile (Table de faits vs Table de dimension Calendrier)
* **Calculs (DAX)** : Création de mesures personnalisées (`CATotal`, `NombreCommandes`, `PanierMoyen`)

## Aperçu du Dashboard
> [Capture 1 : Vue d'ensemble du Dashboard avec les indicateurs clés]
> <img width="1798" height="847" alt="image" src="https://github.com/user-attachments/assets/9202c2cb-4bf6-4f9f-b320-07bcf77b3493" />

## Défis Techniques & Solutions
* **Traitement des données (ETL)** : Gestion des formats régionaux (date et séparateurs décimaux US) pour garantir l'intégrité des calculs.
* **Modélisation relationnelle** : Résolution des conflits de cardinalité (doublons) pour créer une relation fiable entre les ventes et la table Calendrier.
* **Mesures DAX** : Implémentation de calculs dynamiques permettant une mise à jour instantanée des KPIs en fonction des segments sélectionnés.

## Apprentissages
Ce projet m'a permis de maîtriser le cycle de vie d'une donnée, du nettoyage à la visualisation. Il démontre ma rigueur dans le traitement de l'information et ma capacité à transformer des données brutes en outils d'analyse stratégiques exploitables.

---
*Projet réalisé dans le cadre d'un apprentissage approfondi de la Data Analyse.*
