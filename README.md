# Système de Récupération et Suppression des Mots de Passe Vault 

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[English version](README_EN.md)

## Vue d'ensemble | Overview

Système sécurisé de récupération et suppression des mots de passe de VM stockés dans HashiCorp Vault via les pipelines GitLab CI/CD, utilisant des rôles Ansible modulaires.

### Fonctionnalités Clés

- Récupération sécurisée des identifiants depuis Vault
- Support multi-utilisateurs et multi-hotes
- Export sécurisé via ZIP chiffré
- Intégration GitLab CI/CD pour un accès simplifié
- Ciblage flexible des hôtes par groupes d'inventaire
- Rapports détaillés succès/échec
- Export sécurisé au format CSV
- Suppression sécurisée des secrets avec confirmation

### Sécurisation des Exports

1. **Stockage Sécurisé**
   - Génération d'un fichier ZIP protégé par mot de passe
   - Mot de passe unique stocké dans Vault
   - Format horodaté : `passwords_DD-MM-YYYY_HHhMM.zip`

2. **Protection des Données**
   - Chiffrement fort du ZIP
   - Double sécurisation : ZIP protégé et mot de passe dans Vault
   - Nettoyage automatique des fichiers temporaires

### Actions Supportées

1. **Récupération des Mots de Passe** (`ACTION=retrieve`)
   - Action par défaut
   - Support multi-utilisateurs et multi-hosts
   - Export en ZIP chiffré
   - Stockage du mot de passe ZIP dans Vault
   - Rapport détaillé des opérations

2. **Suppression des Secrets** (`ACTION=delete`)
   - Processus en deux étapes :
     1. Vérification (`check_delete`)
     2. Confirmation de suppression (`delete`)
   - Support multi-hôtes et multi-utilisateurs
   - Rapport détaillé des suppressions

### Variables CI/CD

#### Variables Obligatoires

| Variable | Description | Exemple |
|----------|-------------|---------|
| `CAV_ID_TENANT` | ID du tenant dans Vault | `cav01ev01ocb0006023` |

#### Variables Optionnelles

| Variable | Description | Défaut |
|----------|-------------|---------|
| `CI_TARGET_USER` | Compte(s) utilisateur(s) cible(s) | `osadmin` |
| `CI_TARGET_HOST` | Hôte(s) cible(s) | Tous les hôtes |
| `CI_TARGET_GROUP` | Groupe(s) d'inventaire | `all` |
| `ACTION` | Type d'opération | `retrieve` |

### Structure du Projet

```
project/
├── ansible/
│   ├── ansible.cfg
│   ├── vault_password_manager.yml
│   ├── roles/
│   │   └── vault_password_manager/
│   │       ├── README.md
│   │       ├── defaults/
│   │       │   └── main.yml
│   │       ├── handlers/
│   │       │   └── main.yml
│   │       ├── meta/
│   │       │   └── main.yml
│   │       ├── tasks/
│   │       │   ├── main.yml
│   │       │   ├── main_vault_retrieve.yml
│   │       │   ├── main_vault_delete.yml
│   │       │   ├── main_vault_check_delete.yml
│   │       │   ├── retrieve_password_for_host.yml
│   │       │   ├── delete_password_for_host.yml
│   │       │   ├── check_users_for_host.yml
│   │       │   ├── setup_zip_password.yml
│   │       │   └── log_operation.yml
│   │       ├── vars/
│   │       │   └── main.yml
│   │       └── tests/
│   │           ├── inventory
│   │           └── test.yml
├── .gitlab-ci.yml
└── docs/
```

### Guide d'Utilisation Récupération

 **Récupération des Mots de Passe**
   ```bash
   # Via interface GitLab CI/CD
   1. Accéder au pipeline
   2. Sélectionner ACTION=retrieve
   3. Spécifier les cibles (hôtes/groupes/utilisateurs)
   4. Lancer le pipeline
   5. Récupérer l'artifact ZIP dans les résultats du pipeline
   6. Récupérer le mot de passe ZIP dans Vault
   ```
### Accès aux Fichiers ZIP

1. **Localisation**
   - Pipeline GitLab > Jobs > Artifacts
   - Format : `passwords_[DATE]_[HEURE].zip`

2. **Déchiffrement**
   - Récupérer le mot de passe dans Vault
   - Chemin : `[vault_root_path]/CAV/[tenant_id]/Vault_Password_Retrieval_System/password_[timestamp]`
   - Utiliser le mot de passe pour déchiffrer le ZIP

### Guide d'Utilisation Suppression
**Suppression des Secrets (Processus en 2 étapes)**
   ```bash
   # Étape 1 : Vérification
   1. Accéder au pipeline
   2. Sélectionner ACTION=delete
   3. Spécifier les cibles (hôtes/groupes/utilisateurs)
   4. Lancer le pipeline
   5. Examiner le rapport de vérification automatique qui liste :
      - Les secrets trouvés par hôte
      - Les utilisateurs concernés
      - Le nombre total de secrets à supprimer

   # Étape 2 : Confirmation
   6. Le pipeline s'arrête automatiquement à l'étape de confirmation
   7. Examiner une dernière fois le rapport
   8. Cliquer sur le bouton "Play" de l'étape de suppression pour confirmer
   9. Consulter le rapport final de suppression :
      - Nombre de suppressions réussies
      - Nombre de secrets non trouvés
      - Liste des éventuelles erreurs
   ```

### Nouveautés

- Support multi-groupes d'inventaire
- Chiffrement fort des exports ZIP
- Architecture modulaire avec rôles Ansible
- Meilleure gestion des erreurs 
- Support de multiples utilisateurs simultanés
- Diffrentes Stages pour le pipeline de suppression

### Archivage automatique avant suppression

- Les mots de passe supprimés sont automatiquement archivés dans Vault avec un horodatage, garantissant la traçabilité et la possibilité de récupération en cas de besoin.
- La solution respecte la structure standard des rôles Ansible pour une meilleure maintenabilité.
- La documentation et les métadonnées du projet ont été enrichies.

### Prérequis

#### Environnement d'Exécution
Pour exécuter le rôle en local, les outils suivants doivent être installés :
- `ansible`
- `openssl`
- `git`
- La collection Ansible `community.hashi_vault` (`ansible-galaxy collection install community.hashi_vault`)
- La librairie Python `hvac` (`pip install hvac`)

#### Authentification
Le rôle requiert les variables d'environnement suivantes pour s'authentifier à Vault :
- `VAULT_ADDR`: L'URL de votre instance Vault.
- `VAULT_TOKEN`: Un token d'authentification Vault valide.
- `SSH_PRIVATE_KEY`: La clé privée SSH requise par votre configuration Vault.


### Diagrammes du Projet

#### Pipeline CI/CD Workflow
![Pipeline Workflow](docs/FlowChart_Pipeline_FR.png)

#### Diagramme de Séquence
![Sequence Diagram](docs/Sequence_FR.png)

### Documentation Complémentaire

Pour plus d'informations :

- [Documentation projet Détaillée](docs/technical_documentation.md)
  * Architecture détaillée
  * Flux de données
  * Choix techniques
  * Bonnes pratiques implémentées

- [Justifications Techniques](docs/technical_choices.md)
  * Choix d'architecture
  * Décisions de sécurité
  * Compromis techniques
  * Évolutions futures