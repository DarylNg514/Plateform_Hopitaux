# Plateforme de gestion d'un réseau d'hôpitaux

Application web et mobile pour gérer un réseau d'hôpitaux : patients, médecins et infirmiers, personnel, lits, départements, rendez-vous, diagnostics et suivi médical. Projet final réalisé en équipe de quatre dans le cadre du cours 420-RCW-TT (Institut Teccart).

## Objectifs

- Partager les données entre hôpitaux de façon sécurisée, en protégeant la vie privée des patients.
- Intégrer un module d'aide au diagnostic par imagerie médicale (IA).
- Offrir un module de télémédecine avec un chat intelligent (RAG).
- Déployer chaque fonctionnalité comme microservice indépendant.
- Fournir une application mobile qui consomme les API de la plateforme.

## Architecture

Chaque fonctionnalité est un microservice indépendant :

- Gestion des patients
- Gestion des médecins et infirmiers
- Gestion des lits et départements
- Diagnostic et suivi médical (IA)
- Télémédecine
- Application mobile (React Native ou Flutter)

## Technologies

- **Back-end :** Python (FastAPI, Django), ASP.NET Core, Node.js
- **Front-end :** React.js, Next.js
- **Bases de données :** MongoDB Atlas, Snowflake
- **Mobile :** React Native ou Flutter
- **Conteneurs et déploiement :** Docker, Azure, AWS
- **Versionnement :** Git et GitHub

## Remarque

Ce projet a été réalisé en équipe dans un cadre scolaire. Les données médicales utilisées sont fictives.
