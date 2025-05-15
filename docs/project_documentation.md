# Système de Récupération et suppression des Mots de Passe Vault  - Documentation Détaillée

## Vue d'ensemble

Système sécurisé de récupération et suppression des mots de passe de VM stockés dans HashiCorp Vault via les pipelines GitLab CI/CD. Cette solution permet une gestion centralisée et sécurisée des accès aux identifiants système.

### Fonctionnalités Clés

- **Récupération sécurisée des identifiants**
  - Authentification forte via Vault JWT
  - Gestion fine des permissions
  - Traçabilité complète des accès

- **Gestion automatisée des mots de passe**
  - Génération cryptographique via OpenSSL
  - Format normalisé pour tous les exports
  - Rotation automatique des clés temporaires

- **Intégration GitLab CI/CD**
  - Interface utilisateur simplifiée
  - Gestion des droits via GitLab
  - Traçabilité des actions via les pipelines

- **Sécurité renforcée**
  - Chiffrement des données sensibles
  - Nettoyage automatique des fichiers temporaires

### Sécurisation des Exports

1. **Génération du mot de passe ZIP**
   - Utilisation d'OpenSSL pour une génération cryptographique sûre
   - Base64 encoding pour la compatibilité
   - Longueur fixe de 32 caractères
   - Horodatage au format européen (fuseau horaire Paris)

2. **Stockage et Gestion**
   - Architecture hiérarchique dans Vault
   - Chemins standardisés et documentés
   - Expiration automatique des données temporaires
   - Format de nommage unifié : `password_DD-MM-YYYY_HHhMM`

### Actions Détaillées

1. **Récupération des Mots de Passe** (`ACTION=retrieve`)
   - Action par défaut pour plus de sécurité
   - Processus en plusieurs étapes :
     1. Authentification et validation des droits
     2. Génération du mot de passe ZIP
     3. Stockage sécurisé dans Vault
     4. Récupération des secrets
     5. Export au format CSV
     6. Chiffrement ZIP
     7. Nettoyage automatique

2. **Suppression des Secrets** (`ACTION=delete`)
   - Processus sécurisé en deux phases :
     1. Phase de Validation
        - Affichage des éléments à supprimer
        - Vérification des droits
        - Confirmation requise
     2. Phase d'Exécution
        - Suppression des secrets
        - Rapport détaillé

## Configuration Détaillée

### 1. Variables GitLab CI/CD Obligatoires

| Variable | Description | Exemple | 
|----------|-------------|---------|
| `CAV_ID_TENANT` | Identifiant unique du tenant dans Vault | `cav01ev01ocb0006023` | 

### 2. Variables Optionnelles et Comportement

| Variable | Description | Défaut | Format Accepté |
|----------|-------------|---------|---------------|
| `CI_TARGET_USER` | Compte utilisateur cible | `osadmin` | `[a-z_][a-z0-9_-]*[$]?` |
| `CI_TARGET_HOST` | Hôte(s) cible(s) | Tous les hôtes | `host1,host2,host3` |
| `ACTION` | Type d'opération | `retrieve` | `retrieve`/`delete` |
| `CONFIRM_DELETE` | Confirmation de suppression | `false` | `true`/`false` |

## Guide d'Utilisation Détaillé

### Exécution du Pipeline

1. **Accès et Configuration**
   - Navigation : GitLab > Projet > Build > Pipelines 
   - Cliquer sur "New Pipeline"
   - Section "Variables" :
     - Ajouter les variables requises
     - Respecter les formats spécifiés

2. **Configuration des Variables**
   - Valeurs possibles pour `ACTION` :
     - `retrieve` : Mode récupération (défaut)
     - `delete` : Mode suppression
   - Format des hôtes multiples :
     ```
     host1,host2,host3
     ```
   - Validation automatique des formats

3. **Workflow Détaillé**

   **Pour la Récupération :**
   1. Lancement du pipeline `retrieve_vm_passwords`
   2. Suivi de l'exécution dans l'interface GitLab
   3. Téléchargement du ZIP depuis "Job Artifacts"
   4. Récupération du mot de passe dans Vault :
      - Chemin : `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/...`
      - Format : `password_DD-MM-YYYY_HHhMM`

   **Pour la Suppression :**
   1. Premier lancement avec `CONFIRM_DELETE=false`
   2. Vérification des éléments listés
   3. Second lancement avec `CONFIRM_DELETE=true`
   4. Validation du rapport de suppression

### Format des Fichiers de Sortie

**Structure CSV standardisée :**
```csv
hostname,username,password
server1.domain.com,osadmin,PasswordHash1
server2.domain.com,osadmin,PasswordHash2
```

**Caractéristiques :**
- Encodage UTF-8
- Séparateur virgule
- Pas d'échappement des valeurs
- Une ligne par identifiant

## Structure des Chemins Vault

**Hiérarchie complète :**
```
${VAULT_ROOT_PATH}/
└── CAV/
    └── ${CAV_ID_TENANT}/
        └── VMs/
            └── ${VM_NAME}/
                └── users_system/
                    └── ${USERNAME}
```

## Sécurité et Audit

### Protection des Données
- Chiffrement AES-256 pour les ZIP
- Stockage des mots de passe dans Vault uniquement
- Permissions restrictives sur les fichiers (0600)
- Nettoyage automatique des données temporaires

### Conformité
- Gestion sécurisée des secrets
- Protocole de suppression sécurisé
- Documentation complète des processus
