# Justification Technique du Projet

## Introduction

Ce document détaille les choix techniques effectués pour le développement du système de récupération et suppression des mots de passe dans Vault, en tenant compte des contraintes existantes.

## Choix Techniques

### 1. Utilisation d'Ansible avec Rôles

#### Pourquoi Ansible ?
- **Modularité et Maintenabilité**: 
  - Organisation en rôles distincts pour une meilleure lisibilité
  - Séparation des responsabilités par tâches spécifiques
  - Facilité de maintenance et d'évolution du code
  - Structure standardisée et documentée

- **Intégration Native**:
  - Module community.hashi_vault disponible
  - Gestion efficace des tâches séquentielles

### 2. Sécurisation des Exports

#### Format ZIP Chiffré
- **Justification**:
  - Protection double couche :
    * ZIP protégé par mot de passe
    * Mot de passe stocké dans Vault
  - Facilité d'utilisation pour l'utilisateur final
  - Format standard compatible avec tous les systèmes

- **Avantages**:
  - Suppression automatique des fichiers temporaires
  - Isolation des données sensibles
  - Traçabilité des accès via Vault
  - Solution légère et efficace

### 3. Pipeline de Suppression en Deux Stages

#### Pourquoi Cette Architecture ?
- **Sécurité Opérationnelle**:
  - Prévention des suppressions accidentelles
  - Validation humaine obligatoire
  - Rapport détaillé avant confirmation
  - Possibilité d'annulation

- **Avantages du Processus**:
  1. Stage de Vérification :
     - Liste exhaustive des secrets à supprimer
     - Évaluation de l'impact
     - Pas de modification effective
  
  2. Stage de Suppression :
     - Confirmation explicite requise
     - Opération irréversible clairement identifiée
     - Rapport final détaillé

## Impact des Choix Techniques

### Bénéfices
1. **Maintenance**:
   - Code modulaire et réutilisable
   - Documentation intégrée
   - Structure claire et évolutive

2. **Sécurité**:
   - Protection des données exportées
   - Processus de suppression sécurisé
   - Traçabilité des opérations

3. **Expérience Utilisateur**:
   - Interface GitLab CI/CD familière
   - Processus clair et documenté
   - Rapports détaillés à chaque étape

### Limitations Acceptées
- Dépendance à l'infrastructure Vault existante
- Nécessité d'accès GitLab
- Stockage temporaire des mots de passe en ZIP