# Ansible Role: vault_password_manager

Ce rôle Ansible est un outil puissant pour gérer de manière centralisée et sécurisée les mots de passe de machines virtuelles (VM) stockés dans HashiCorp Vault.

Il a été conçu pour être simple, robuste et facilement intégrable dans des playbooks Ansible existants.

## Fonctionnalités Principales

- **Récupération sécurisée** des identifiants depuis Vault.
- **Suppression sécurisée** des secrets avec un processus de confirmation en deux étapes (`check_delete` puis `delete`).
- **Archivage automatique** des secrets avant leur suppression pour garantir la traçabilité.
- **Export** des mots de passe récupérés dans un fichier ZIP chiffré, avec le mot de passe stocké dans Vault.
- **Journalisation** des opérations effectuées.
- **Ciblage flexible** des hôtes via des noms directs (`target_host`) ou des groupes d'inventaire (`target_group`).

## Comment ajouter ce rôle à votre projet

Pour utiliser ce rôle, vous devez le déclarer comme une dépendance dans votre projet Ansible.

1.  À la racine de votre projet Ansible, créez ou ouvrez le fichier `requirements.yml`.
2.  Ajoutez les lignes suivantes pour inclure ce rôle depuis son dépôt Git :

    ```yaml
    # requirements.yml
    roles:
      - name: vault_password_manager
        src: git+https://sourcehub.orange-business.com/ocbmca/mpi_poc_vault_retrieve.git
        version: votre_nom_de_branche # Remplacez par le nom de votre branche, ex: feat/mon-role
    ```

3.  Exécutez la commande suivante pour télécharger et installer le rôle dans votre répertoire `roles/` :

    ```bash
    ansible-galaxy install -r requirements.yml
    ```

## Prérequis

Avant d'utiliser le rôle, assurez-vous que la machine qui exécute Ansible dispose de :
- `ansible`
- `openssl`
- La collection Ansible `community.hashi_vault` (`ansible-galaxy collection install community.hashi_vault`)
- La librairie Python `hvac` (`pip install hvac`)

De plus, les **variables d'environnement suivantes sont nécessaires** pour l'authentification à Vault :
- `VAULT_ADDR`: L'URL de votre instance Vault.
- `VAULT_TOKEN`: Un token d'authentification Vault valide.

## Variables du Rôle

Personnalisez le comportement du rôle en modifiant les variables suivantes lors de son appel.

### Variables Obligatoires

Les variables suivantes **doivent être définies** pour que le rôle puisse fonctionner :

| Variable | Description |
| :--- | :--- |
| `tenant_id` | L'identifiant unique du tenant dans Vault où se trouvent les secrets. |
| `vault_root_path`| Le chemin racine des projets dans Vault (ex: `prj_mon_namespace`). |

### Variables Optionnelles

| Variable | Description | Défaut |
| :--- | :--- | :--- |
| `action` | Action à exécuter : `retrieve`, `delete`, ou `check_delete`. | `retrieve` |
| `target_host` | Hôte(s) cible(s). **Accepte une liste séparée par des virgules** (ex: `"vm1,vm2"`). Si non fourni, le rôle utilise `target_group`. | `""` |
| `target_group`| Groupe(s) d'inventaire à cibler si `target_host` est vide. **Accepte une liste séparée par des virgules** (ex: `"linux,db"`). | `all` |
| `target_user` | Compte(s) utilisateur(s) cible(s). **Accepte une liste séparée par des virgules** (ex: `"admin,root"`). | `osadmin` |
| `zip_password` | Mot de passe pour l'archive ZIP. S'il n'est pas fourni, un mot de passe robuste est généré automatiquement. | `""` |
| `timestamp` | Horodatage pour les fichiers (généré automatiquement si non fourni). | `""` |

## Exemples d'Utilisation Détaillés

Voici comment appeler le rôle dans un playbook pour différents scénarios.

### Scénario 1 : Récupérer le mot de passe `osadmin` pour plusieurs machines

```yaml
- hosts: localhost
  connection: local
  gather_facts: no

  roles:
    - role: vault_password_manager
      vars:
        action: retrieve
        target_host: "vm-prod-01,vm-prod-02,vm-prod-03"
        target_user: "osadmin"
        tenant_id: "cav01ev01ocb0006023"
        vault_root_path: "prj_my_project"
```

### Scénario 2 : Récupérer les mots de passe pour plusieurs utilisateurs sur une machine

```yaml
- hosts: localhost
  connection: local
  gather_facts: no

  roles:
    - role: vault_password_manager
      vars:
        action: retrieve
        target_host: "vm-dev-01"
        target_user: "admin,root,user_app"
        tenant_id: "cav01ev01ocb0006023"
        vault_root_path: "prj_my_project"
```

### Scénario 3 : Récupérer les mots de passe de tous les hôtes du groupe `linux`

Le rôle utilisera automatiquement le `target_group` car `target_host` n'est pas défini.

```yaml
- hosts: localhost
  connection: local
  gather_facts: no

  roles:
    - role: vault_password_manager
      vars:
        action: retrieve
        target_group: "linux"
        tenant_id: "cav01ev01ocb0006023"
        vault_root_path: "prj_my_project"
```

### Scénario 4 : Supprimer un secret de manière sécurisée

Le processus se fait en deux temps : d'abord vérifier, puis confirmer la suppression.

**Étape 1 : Vérifier les secrets à supprimer (`check_delete`)**

Ce playbook ne supprime rien, il ne fait qu'afficher ce qui *serait* supprimé.

```yaml
- hosts: localhost
  connection: local
  gather_facts: no

  roles:
    - role: vault_password_manager
      vars:
        action: check_delete
        target_host: "vm-to-decommission"
        target_user: "osadmin"
        tenant_id: "cav01ev01ocb0006023"
        vault_root_path: "prj_my_project"
```

**Étape 2 : Confirmer la suppression (`delete`)**

Après avoir examiné le résultat de l'étape 1, lancez ce playbook pour effectuer la suppression.

```yaml
- hosts: localhost
  connection: local
  gather_facts: no

  roles:
    - role: vault_password_manager
      vars:
        action: delete
        target_host: "vm-to-decommission"
        target_user: "osadmin"
        tenant_id: "cav01ev01ocb0006023"
        vault_root_path: "prj_my_project"
```

## Licence

MIT