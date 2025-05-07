# User Guide - Password Retrieval System

## Overview
This project provides a secure mechanism to retrieve virtual machine (VM) passwords stored in HashiCorp Vault through GitLab CI/CD pipelines, allowing controlled and auditable access.

## Architecture
The system includes the following components:

1. **GitLab CI/CD Pipeline**: User interface and execution environment
2. **HashiCorp Vault**: Secure credentials storage
3. **Ansible Playbooks**: Retrieval process orchestration

## Initial Setup

### 1. GitLab CI/CD Variables

Configure these variables in `Settings > CI/CD > Variables`:

| Variable | Description | Example | Required |
|----------|-------------|---------|----------|
| `CAV_ID_TENANT` | Vault tenant ID | `cav01ev01ocb0006023` | Yes |
| `ZIP_ENCRYPTION_PASSWORD` | ZIP password | `ComplexPassword123!` | Yes |

### 2. Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `TARGET_USER` | Target user account | `osadmin` |
| `TARGET_HOST` | Target host(s) | All hosts |

## Usage

### Standard Execution

1. Go to `CI/CD > Pipelines`
2. Select "retrieve_vm_passwords" job
3. Click "Run Pipeline"
4. Passwords will be exported in an encrypted ZIP file

### Results Retrieval

1. In `CI/CD > Jobs`:
   - Download the `passwords.zip` artifact
   - Use the defined ZIP password to decrypt

### File Format

The CSV file contains three columns:
```csv
hostname,username,password
server1,osadmin,password1
server2,osadmin,password2
```

## Security

- Passwords only available in encrypted ZIP
- Strong authentication via Vault
- Automatic cleanup of temporary data
- Detailed audit logs

## Path Structure

Vault paths follow this pattern:
```
${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/VMs/${VM_NAME}/users_system/${USERNAME}
```