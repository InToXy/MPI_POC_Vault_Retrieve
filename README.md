# Système de Récupération et suppression des Mots de Passe Vault 

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[English version](README_EN.md)

## Vue d'ensemble | Overview

Système sécurisé de récupération et suppression des mots de passe de VM stockés dans HashiCorp Vault via les pipelines GitLab CI/CD.

### Fonctionnalités Clés

- Récupération sécurisée des identifiants depuis Vault
- Génération automatique des mots de passe ZIP via OpenSSL
- Stockage sécurisé des mots de passe ZIP dans Vault
- Intégration GitLab CI/CD pour un accès simplifié
- Ciblage flexible des hôtes et utilisateurs
- Rapports détaillés succès/échec
- Export sécurisé au format CSV/ZIP
- Suppression sécurisée des secrets avec confirmation

### Sécurisation des Exports

1. **Génération du mot de passe ZIP**
   - Génération automatique via `openssl rand -base64 32`
   - Unique pour chaque exécution
   - Format timestamp : `DD-MM-YYYY_HHhMM`

2. **Stockage du mot de passe**
   - Stocké automatiquement dans Vault
   - Chemin : `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/Vault_Password_Retrieval_System/`
   - Nom du secret : `password_[DATE]_[HEURE]` (ex: `password_14-05-2025_15h30`)

### Actions Supportées

1. **Récupération des Mots de Passe** (`ACTION=retrieve`)
   - Action par défaut
   - Génère un ZIP protégé
   - Stocke le mot de passe dans Vault
   - Crée un rapport détaillé

2. **Suppression des Secrets** (`ACTION=delete`)
   - Processus en deux étapes :
     1. Première exécution : affichage des éléments à supprimer
     2. Confirmation via `CONFIRM_DELETE=true`
   - Rapport détaillé des suppressions
   - Support multi-hôtes

## Prérequis

- Accès GitLab avec droits d'exécution CI/CD
- Instance Vault configurée avec les chemins et politiques appropriés
- Inventaire des VMs cibles configuré

## Variables Paramétrables

### Variables Obligatoires

| Variable | Description | Exemple |
|----------|-------------|---------|
| `CAV_ID_TENANT` | ID du tenant dans Vault | `cav01ev01ocb0006023` |

### Variables Optionnelles

| Variable | Description | Défaut |
|----------|-------------|---------|
| `CI_TARGET_USER` | Compte utilisateur cible | `osadmin` |
| `CI_TARGET_HOST` | Hôte(s) cible(s) | Tous les hôtes de l'inventaire |
| `ACTION` | Type d'opération (`retrieve`/`delete`) | `retrieve` |
| `CONFIRM_DELETE` | Confirmation de suppression | `false` |

## Guide d'Utilisation

### Exécution du Pipeline

1. **Accéder au Pipeline**
   - Aller dans GitLab > Projet > Build > Pipelines
   - Cliquer sur "New Pipeline" en haut à droite

2. **Configuration des Variables**
   - `ACTION` : Choisir l'opération
     - `retrieve` : Récupération des mots de passe (défaut)
     - `delete` : Suppression des secrets
   - `CI_TARGET_USER` : Spécifier l'utilisateur (défaut: osadmin)
   - `CI_TARGET_HOST` : Spécifier la/les machine(s)
     - Format: `host1,host2,host3` pour plusieurs machines
     - Laisser vide pour tous les hôtes

3. **Utilisations**

   **Pour la Récupération (`ACTION=retrieve`) :**
   - Lancer le pipeline
   - Attendre la fin de l'exécution
   - Télécharger le ZIP depuis les artéfacts
   - Récupérer le mot de passe dans Vault (chemin détaillé plus bas)

   **Pour la Suppression (`ACTION=delete`) :**
   - Première exécution : laisser `CONFIRM_DELETE=false`
   - Vérifier les éléments à supprimer dans les logs
   - Relancer avec `CONFIRM_DELETE=true` pour confirmer

### Localisation des Fichiers

1. **ZIP avec les Mots de Passe**
   - Disponible dans les artéfacts du pipeline
   - Expire après 1 jour

2. **Mot de Passe du ZIP**
   - Stocké dans Vault
   - Chemin : `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/Vault_Password_Retrieval_System/`
   - Format : `password_DD-MM-YYYY_HHhMM`

## Points Clés de Sécurité

### Protection des Données
- Génération automatique des mots de passe ZIP via OpenSSL
- Stockage sécurisé des mots de passe dans Vault

## Documentation Détaillée

- [Justifications Technique](docs/technical_justification.md) - Explications des choix techniques et de l'architecture
- [Documentation Détaillé](docs/project_documentation.md) - Guide détaillé d'utilisation et de configuration

## Structure du Projet

```
├── .gitlab-ci.yml              # Configuration du pipeline CI/CD
├── ansible/
│   ├── ansible.cfg                   # Configuration Ansible
│   ├── main_vault_retrieve.yml       # Playbook principal de récupération
│   ├── retrieve_password_for_host.yml # Module de récupération par hôte
│   ├── delete_vault_secret.yml       # Playbook de suppression
│   ├── delete_user_from_host.yml     # Module de suppression par hôte
│   └── setup_vault_password.yml      # Configuration du mot de passe ZIP
├── docs/
│   ├── project_documentation.md      # Documentation détaillée (FR)
│   ├── project_documentation_en.md   # Documentation détaillée (EN)
│   ├── technical_justification.md    # Justifications techniques (FR)
│   ├── technical_justification_en.md # Justifications techniques (EN)
│   └── schema_fonctionnel.png       # Diagramme fonctionnel
├── README.md                   # Documentation principale (FR)
└── README_EN.md               # Documentation principale (EN)
```
## Schema Fonctionnel

![Schéma Fonctionnel](docs/Flow-chart.png)