# Documentation Détaillée - Système de Gestion des Mots de Passe Vault

## Vue d'ensemble

Système sécurisé de récupération et suppression des mots de passe de VM stockés dans HashiCorp Vault, utilisant des pipelines GitLab CI/CD et des rôles Ansible modulaires.

### Architecture Technique

1. **Composants Principaux**
   - HashiCorp Vault : 
     * Stockage sécurisé des secrets
     * Gestion fine des accès par JWT
     * Version supportée : ≥ 1.12.0
     * Authentification par token et JWT
   - GitLab CI/CD : 
     * Orchestration des pipelines
     * Gestion des artifacts
     * Stages de validation
     * Variables d'environnement sécurisées
   - Ansible : 
     * Automatisation et rôles modulaires
     * Collection community.hashi_vault
     * Gestion idempotente des opérations
     * Templates Jinja2 pour les rapports
   - OpenSSL : 
     * Génération cryptographique des mots de passe ZIP
     * Algorithmes : AES-256-CBC
     * Longueur clés : 256 bits
     * Format de sortie : Base64

2. **Structure des Rôles**
 ```
vault_password_manager/
├── README.md
├── defaults/
│   └── main.yml                    # Variables par défaut du rôle
├── handlers/
│   └── main.yml                    # Handlers du rôle
├── meta/
│   └── main.yml                    # Métadonnées Ansible Galaxy
├── tasks/
│   ├── main.yml                    # Point d'entrée, gestion des actions
│   ├── main_vault_retrieve.yml     # Orchestration récupération
│   ├── main_vault_delete.yml       # Orchestration suppression
│   ├── main_vault_check_delete.yml # Vérification pré-suppression
│   ├── retrieve_password_for_host.yml  # Récupération par hôte
│   ├── delete_password_for_host.yml    # Suppression par hôte
│   ├── check_users_for_host.yml        # Vérification par hôte
│   ├── setup_zip_password.yml          # Gestion ZIP et mots de passe
│   └── log_operation.yml               # Journalisation des opérations
├── vars/
│   └── main.yml                    # Variables internes du rôle
└── tests/
    ├── inventory                   # Inventaire de test
    └── test.yml                    # Playbook de test
```

### Fonctionnalités Détaillées

1. **Récupération des Mots de Passe**
   - Processus automatisé en plusieurs étapes :
     1. Authentification Vault (JWT)
     2. Vérification des droits d'accès
     3. Génération mot de passe ZIP (OpenSSL)
     4. Récupération des secrets
     5. Export CSV sécurisé
     6. Création ZIP chiffré
     7. Stockage mot de passe ZIP dans Vault
     8. Nettoyage des fichiers temporaires

2. **Suppression des Secrets**
   - Processus sécurisé en deux stages :
     * Stage 1 : Vérification
       1. Scan des secrets existants
       2. Génération rapport détaillé
       3. Liste des impacts potentiels
     * Stage 2 : Suppression
       1. Confirmation manuelle requise
       2. Suppression sécurisée
       3. Rapport final détaillé

### Configuration Détaillée

1. **Variables GitLab CI/CD**

   **Obligatoires :**
   | Variable | Description | Exemple |
   |----------|-------------|---------|
   | `CAV_ID_TENANT` | ID du tenant | `cav01ev01ocb0006023` |

   **Optionnelles :**
   | Variable | Description | Défaut |
   |----------|-------------|---------|
   | `CI_TARGET_USER` | Utilisateurs | `osadmin` |
   | `CI_TARGET_HOST` | Hôtes cibles | `all` |
   | `CI_TARGET_GROUP` | Groupes | `all` |
   | `ACTION` | Opération | `retrieve` |

2. **Structure Vault**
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

### Guide d'Utilisation Détaillé

1. **Récupération des Mots de Passe**
   ```bash
   # Via interface GitLab CI/CD
   1. Accéder au pipeline
   2. Sélectionner ACTION=retrieve
   3. Spécifier les cibles (hôtes/groupes/utilisateurs)
   4. Lancer le pipeline
   5. Récupérer l'artifact ZIP dans les résultats du pipeline
   6. Récupérer le mot de passe ZIP dans Vault
   ```

2. **Suppression des Secrets (Processus en 2 étapes)**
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
   8. Cliquer sur le bouton "Play" de étape de suppression pour confirmer
   9. Consulter le rapport final de suppression :
      - Nombre de suppressions réussies
      - Nombre de secrets non trouvés
      - Liste des éventuelles erreurs
   ```

### Sécurité et Conformité

1. **Protection des Données**
   - Authentification JWT avec Vault
   - Chiffrement AES-256 des ZIP
   - Permissions restrictives (0600)
   - Nettoyage automatique
   - Audit complet des accès

2. **Bonnes Pratiques**
   - Principe du moindre privilège
   - Isolation des tâches
   - Validation multi-niveaux
   - Traçabilité complète
   - Documentation exhaustive

### Rapports et Logs

1. **Format des Exports**
   ```csv
   hostname,username,password
   host1,user1,xxxxx
   host2,user2,xxxxx
   ```

2. **Rapports de Suppression**
   - Nombre de succès/échecs
   - Liste détaillée par hôte
   - Horodatage des opérations
   - Utilisateurs impactés

### Maintenance et Support

1. **Dépendances**
   - HashiCorp Vault
   - GitLab Enterprise/Community
   - Ansible Core ≥ 2.12
   - Python ≥ 3.8
   - OpenSSL ≥ 1.1.1

2. **Résolution des Problèmes**
   - Logs détaillés dans GitLab
   - Traçage des opérations Vault
   - Messages d'erreur explicites
   - Documentation des cas courants

### Processus Techniques Détaillés

1. **Génération des Mots de Passe ZIP**
   ```bash
   # Commande OpenSSL utilisée
   openssl rand -base64 32 | cut -c1-20
   ```

2. **Format du Fichier CSV**
   ```csv
   "hostname","username","password"
   "host1.domain.com","user1","xxxxx"
   # Séparateur: virgule (,)
   # Encodage: UTF-8
   # BOM: Non
   ```

3. **Structure des Chemins Vault**
   ```
   ${VAULT_ROOT_PATH}/
   ├── CAV/
   │   └── ${CAV_ID_TENANT}/
   │       ├── VMs/
   │       │   └── ${VM_NAME}/
   │       │       └── users_system/
   │       │           └── ${USERNAME}
   │       └── Vault_Password_Retrieval_System/
   │           └── password_${TIMESTAMP}
   ```

4. **Mécanismes de Sécurité**
   - Permissions fichiers :
     * CSV temporaire : 0600
     * ZIP : 0644
     * Clés SSH : 0400
   - Nettoyage :
     * Suppression immédiate post-export
     * Force avec `shred -u`
     * Vérification d'existence
