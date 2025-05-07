# Système de Récupération des Mots de Passe Vault | Vault Password Retrieval System

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[English version](README_EN.md)

## Vue d'ensemble | Overview

Système sécurisé de récupération des mots de passe de VM stockés dans HashiCorp Vault via les pipelines GitLab CI/CD.

### Fonctionnalités Clés

- Récupération sécurisée des identifiants depuis Vault
- Intégration GitLab CI/CD pour un accès simplifié
- Ciblage flexible des hôtes et utilisateurs
- Rapports détaillés succès/échec
- Export sécurisé au format CSV/ZIP


## Prérequis

- Accès GitLab avec droits d'exécution CI/CD
- Instance Vault configurée avec les chemins et politiques appropriés
- Inventaire des VMs cibles configuré

## Variables Paramétrables

### Variables Obligatoires

| Variable | Description | Exemple |
|----------|-------------|---------|
| `CAV_ID_TENANT` | ID du tenant dans Vault | `cav01ev01ocb0006023` |
| `ZIP_ENCRYPTION_PASSWORD` | Mot de passe du ZIP | `MotDePasseComplexe123!` |

### Variables Optionnelles

| Variable | Description | Défaut |
|----------|-------------|---------|
| `TARGET_USER` | Compte utilisateur cible | `osadmin` |
| `TARGET_HOST` | Hôte(s) cible(s) | Tous les hôtes |

## Schéma Fonctionnel

![Schéma fonctionnel](docs/schema_fonctionnel.png)

Le schéma ci-dessus illustre le flux de travail complet du système :
- **Système** (GitLab CI/CD) : Gestion du pipeline et des variables
- **Stockage** (HashiCorp Vault) : Stockage sécurisé des mots de passe
- **Processus** (Ansible) : Orchestration et traitement des données

### Flux de Travail
1. Démarrage par l'utilisateur
2. Authentification auprès de Vault
3. Récupération des mots de passe
4. Génération des fichiers sécurisés
5. Livraison du ZIP chiffré

## Documentation Détaillée

- [Documentation Technique](docs/technical_justification.md) - Explications des choix techniques et de l'architecture
- [Guide d'Utilisation](docs/project_documentation.md) - Guide détaillé d'utilisation et de configuration

## Structure du Projet

```
├── .gitlab-ci.yml              # Configuration du pipeline CI/CD
├── ansible/
│   ├── main_vault_retrieve.yml       # Playbook principal
│   └── retrieve_password_for_host.yml # Tâches par hôte
├── docs/
│   ├── project_documentation.md      # Documentation détaillée
│   └── technical_justification.md    # Justifications techniques
└── README.md                   # Documentation principale
```

## Sécurité

- Chiffrement des mots de passe dans le ZIP
- Authentification forte via Vault
- Nettoyage automatique des données sensibles