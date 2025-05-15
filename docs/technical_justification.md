# Justification Technique du Projet

## Introduction

Ce document détaille les choix techniques et architecturaux de notre système de gestion des mots de passe Vault, incluant la récupération et la suppression sécurisée des secrets.

## Choix Techniques Principaux

### 1. Architecture Globale

#### HashiCorp Vault
- **Choix de la Solution**:
  - Gestion centralisée des secrets
  - Support natif des tokens JWT
  - Modèle de sécurité éprouvé
  - API REST standardisée

- **Organisation des Données**:
  - Structure hiérarchique claire
  - Séparation par tenant
  - Isolation des environnements
  - Chemins standardisés

### 2. Ansible comme Outil d'Orchestration

#### Avantages Clés
- **Modularité**: 
  - Organisation en tâches
  - Séparation des responsabilités
  - Maintenance simplifiée

- **Gestion des Erreurs**: 
  - Blocs try/rescue robustes
  - Traçabilité des opérations

#### Structure du Code
- **Playbooks Spécialisés**: 
  - Récupération des mots de passe
  - Suppression des secrets
  - Configuration des accès

### 3. Intégration GitLab CI/CD

#### Pipeline Design
- **Stages Distincts**:
  - Validation des paramètres
  - Exécution des opérations

- **Sécurité**:
  - Variables d'environnement protégées
  - Tokens temporaires
  - Accès restreints

### 4. Gestion des Artéfacts

#### Format CSV
- **Standardisation**: 
  - Structure simple et documentée
  - Compatibilité maximale
  - Pas d'échappement complexe

#### Protection des Données
- **Chiffrement**:
  - AES-256 pour les ZIP
  - Génération cryptographique des mots de passe
  - OpenSSL pour la sécurité

- **Stockage Temporaire**:
  - Permissions Unix restrictives (0600)
  - Nettoyage automatique
  - Isolation des données

### 5. Sécurisation des Processus

#### Récupération des Secrets
- **Authentification**:
  - JWT tokens

- **Export Sécurisé**:
  - ZIP protégé par mot de passe
  - Mot de passe stocké dans Vault
  - Durée de vie limitée

#### Suppression des Secrets
- **Processus en Deux Phases**:
  - Validation préalable
  - Confirmation explicite requise

## Considérations Techniques

### Performance
- Optimisation des requêtes API

### Maintenabilité
- Documentation exhaustive
- Code modulaire

### Sécurité
- **Protection des Données**:
  - chiffrement
  - Rotation des clés
  - Nettoyage systématique

- **Audit**:
  - Horodatage précis

### Conformité
- Protocoles sécurisés
- Documentation technique complète