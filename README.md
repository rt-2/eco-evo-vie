# 🌿 Eco Evo Vie — Portail Coopératif

**L'action concrète vers un monde de coopération.**

Portail de gestion organisationnelle pour **Life One Enterprise**, une entreprise coopérative à vocation écologique et sociale.

---

## 🎯 Objectif

Eco Evo Vie est une plateforme web interne permettant aux membres de la coopérative de :

- Coordonner leurs activités et contributions
- Suivre les rapports de travail et les compétences acquises
- Communiquer via une messagerie interne et un fil d'actualité
- Gérer les ressources à travers un système de points d'échange
- Assurer la transparence des opérations via des archives et des statistiques

---

## ⚙️ Fonctionnalités principales

### 👥 Gestion des membres
- Création et activation de comptes membres (par confirmation email)
- Réinitialisation de mot de passe par clé de sécurité
- Contrôle d'accès basé sur les rôles et postes assignés

### 🏗️ Structure organisationnelle
- **17 Champs d'activité** : Construction, Architecture, Recyclage, Information, Énergie, Ingénierie, Transport, Nettoyage, Communication, Événements, Santé, Écosystème, Nutrition, Matériaux, Sciences sociales, Recherche, Life One
- **8 Divisions** : Défi, Communication, Diffusion, Trésorerie, Production, Qualification, Relations, Administration
- Assignation de postes avec périodes de validité et suivi de progression

### 📋 Rapports de travail & Points
- Création de rapports avec localisation et horodatage
- Système de points récompensant les contributions
- Vérification des compétences par étapes de qualification
- Pièces jointes (images) aux rapports
- Historique et audit des modifications

### 💬 Communication
- Messagerie interne (boîte de réception, envoyés, corbeille)
- Fil d'actualité : **Sujets** (discussions) et **Événements**
- Système de commentaires sur les sujets
- Fil personnalisé selon les divisions de l'utilisateur

### 💰 Trésorerie
- Suivi des transactions financières
- Archivage des opérations comptables
- Gestion budgétaire par division

### 📂 Registres
- Gestion des clients (potentiels et confirmés)
- Bibliothèque de documents
- Suivi des tâches et points de distribution
- Répertoire des membres
- Cartographie des bureaux (support KML)
- Statistiques et graphiques de communication

### 🏆 Wall of Fame
- Classement des membres selon les points accumulés

---

## 🛠️ Stack technique

| Couche | Technologie |
|--------|------------|
| Backend | PHP (OOP + procédural) |
| Base de données | MySQL via PDO |
| Frontend | HTML5, CSS3, jQuery 3.1.1 |
| Authentification | Sessions PHP + confirmation email |
| Serveur | Fuseau horaire America/Toronto |

---

## 🌐 Domaines

Le portail est configuré pour fonctionner sur :
- `portail.ecoevovie.org` — environnement de production
- `test.ecoevovie.org` — environnement de test
- `ecoevovie.org` — site principal

---

## 🔐 Accès & Sécurité

- Accès réservé aux membres inscrits et activés
- Création de membres réservée à la Division Communication (Étape 1)
- Assignation de postes réservée à la Division Trésorerie
- Contrôle d'accès granulaire par poste et division

---

## 📁 Structure du projet

```
/
├── index.php               # Page de connexion publique
├── portail.php             # Tableau de bord principal
├── config.php              # Configuration centrale (DB, constantes)
├── includes/               # Classes et fonctions PHP
│   ├── membres.class.inc.php
│   ├── postes.class.inc.php
│   ├── rapports.class.inc.php
│   ├── messages.class.inc.php
│   └── ...
├── layout/                 # Composants HTML réutilisables
├── actualite/              # Gestion du fil d'actualité
├── reports/                # Création et révision des rapports
├── registres/              # Gestion des registres
├── tresorerie/             # Module financier
├── mail/                   # Endpoints AJAX messagerie
├── styles/                 # Feuilles de style CSS
└── scripts/                # Bibliothèques JavaScript
```

---

## 🤝 Contribuer

Ce projet est développé pour et par la coopérative **Life One Enterprise**.  
Pour toute question ou contribution, contacter l'équipe interne via le portail.

---

*Eco Evo Vie — Vers un monde de coopération concrète.*
