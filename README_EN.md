# Vault Password Retrieval and Deletion System

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[Version française](README.md)

## Overview | Overview

Secure system for retrieving and deleting VM passwords stored in HashiCorp Vault via GitLab CI/CD pipelines, using modular Ansible roles.

### Key Features

- Secure credential retrieval from Vault
- Multi-user and multi-host support
- Secure export via encrypted ZIP
- GitLab CI/CD integration for simplified access
- Flexible targeting of hosts by inventory groups
- Detailed success/failure reports
- Secure export in CSV format
- Secure secret deletion with confirmation

### Export Security

1. **Secure Storage**
   - Generation of a password-protected ZIP file
   - Unique password stored in Vault
   - Timestamped format: `passwords_DD-MM-YYYY_HHhMM.zip`

2. **Data Protection**
   - Strong ZIP encryption
   - Double security: Protected ZIP and password in Vault
   - Automatic cleanup of temporary files

### Supported Actions

1. **Password Retrieval** (`ACTION=retrieve`)
   - Default action
   - Multi-user and multi-host support
   - Export in encrypted ZIP
   - ZIP password storage in Vault
   - Detailed operations report

2. **Secret Deletion** (`ACTION=delete`)
   - Two-step process:
     1. Verification (`check_delete`)
     2. Deletion confirmation (`delete`)
   - Multi-host and multi-user support
   - Detailed deletion report

### CI/CD Variables

#### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CAV_ID_TENANT` | Tenant ID in Vault | `cav01ev01ocb0006023` |

#### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `CI_TARGET_USER` | Target user account(s) | `osadmin` |
| `CI_TARGET_HOST` | Target host(s) | All hosts |
| `CI_TARGET_GROUP` | Inventory group(s) | `all` |
| `ACTION` | Operation type | `retrieve` |

### Project Structure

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

### Retrieval Usage Guide

 **Password Retrieval**
   ```bash
   # Via GitLab CI/CD interface
   1. Access the pipeline
   2. Select ACTION=retrieve
   3. Specify targets (hosts/groups/users)
   4. Launch the pipeline
   5. Retrieve ZIP artifact from pipeline results
   6. Retrieve ZIP password from Vault
   ```
### ZIP File Access

1. **Location**
   - GitLab Pipeline > Jobs > Artifacts
   - Format: `passwords_[DATE]_[TIME].zip`

2. **Decryption**
   - Retrieve password from Vault
   - Path: `[vault_root_path]/CAV/[tenant_id]/Vault_Password_Retrieval_System/password_[timestamp]`
   - Use the password to decrypt the ZIP

### Deletion Usage Guide
**Secret Deletion (2-step process)**
   ```bash
   # Step 1: Verification
   1. Access the pipeline
   2. Select ACTION=delete
   3. Specify targets (hosts/groups/users)
   4. Launch the pipeline
   5. Examine the automatic verification report which lists:
      - Secrets found per host
      - Affected users
      - Total number of secrets to delete

   # Step 2: Confirmation
   6. Pipeline automatically stops at confirmation step
   7. Review the report one last time
   8. Click the "Play" button of the deletion step to confirm
   9. Check the final deletion report:
      - Number of successful deletions
      - Number of secrets not found
      - List of any errors
   ```

### New Features

- Multi-inventory group support
- Strong ZIP encryption
- Modular architecture with Ansible roles
- Better error handling
- Multiple simultaneous user support
- Different Stages for deletion pipeline

### Automatic archiving before deletion

- Deleted passwords are automatically archived in Vault with a timestamp, ensuring traceability and the possibility of recovery if needed.
- The solution follows the standard structure of Ansible roles for better maintainability.
- Project documentation and metadata have been improved.

### Prerequisites

#### Execution Environment
To run the role locally, the following tools must be installed:
- `ansible`
- `openssl`
- `git`
- The `community.hashi_vault` Ansible collection (`ansible-galaxy collection install community.hashi_vault`)
- The `hvac` Python library (`pip install hvac`)

#### Authentication
The role requires the following environment variables to be set for Vault authentication:
- `VAULT_ADDR`: The URL of your Vault instance.
- `VAULT_TOKEN`: A valid Vault authentication token.
- `SSH_PRIVATE_KEY`: The SSH private key required by your Vault setup.


### Project Diagrams

#### Pipeline CI/CD Workflow
![Pipeline Workflow](docs/FlowChart_Pipeline_EN.png)

#### Sequence Diagram
![Sequence Diagram](docs/Sequence_EN.png)

### Additional Documentation

For more information:

- [Detailed Project Documentation](docs/technical_documentation_en.md)
  * Detailed architecture
  * Data flows
  * Technical choices
  * Implemented best practices

- [Technical Justification](docs/technical_choices_en.md)
  * Architecture choices
  * Security decisions
  * Technical trade-offs
  * Future developments

