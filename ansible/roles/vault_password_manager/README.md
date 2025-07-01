# vault_password_manager

Ce rôle Ansible permet de gérer la récupération, la vérification et la suppression sécurisée de mots de passe dans HashiCorp Vault, avec export chiffré et journalisation.

## Exemple d’utilisation

```yaml
- hosts: localhost
  roles:
    - role: vault_password_manager
      vars:
        action: retrieve
        target_user: osadmin
        target_host: "vm1,vm2"
        tenant_id: "mon_tenant"
        vault_root_path: "secret"
        zip_password: "mon_mdp_zip"
        timestamp: "20250701_120000"
```
