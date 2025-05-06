# Vault Password Retrieval System

## Overview
This project provides a secure mechanism to retrieve virtual machine (VM) passwords stored in HashiCorp Vault using GitLab CI/CD pipelines. It allows users to access passwords for specific VMs and user accounts in a controlled and auditable way, leveraging Ansible for automation and HashiCorp Vault for secure credential storage.

## Architecture
The system consists of the following components:

1. **GitLab CI/CD Pipeline**: Provides the execution environment and user interface for retrieving passwords.
2. **HashiCorp Vault**: Serves as the secure storage for VM credentials, organized by tenant and VM.
3. **Ansible Playbooks**: Orchestrate the password retrieval process.

## Components

### GitLab CI/CD Configuration (`.gitlab-ci.yml`)
This file defines the CI/CD pipeline that enables password retrieval:

- **Authentication Process**: Configures necessary tools and authenticates with HashiCorp Vault.
- **Job Configuration**: Sets up the execution environment and defines variables.
- **Manual Execution**: The job is configured to run manually to prevent accidental password exposure.

### Ansible Playbooks

#### `main_vault_retrieve.yml`
The main playbook that:
- Initializes variables and processes input parameters
- Splits target hosts into individual entries for processing
- Loops through each host to retrieve passwords
- Generates summary reports on successful and failed retrievals
- Controls whether passwords are displayed in the CI/CD output

#### `retrieve_password_for_host.yml`
A task file that:
- Attempts to retrieve a specific password from Vault
- Handles successes by storing the password in a dictionary
- Handles failures by tracking failed hosts

## Usage

### Prerequisites
- Access to the GitLab repository
- Appropriate permissions to run manual CI/CD jobs
- Vault credentials properly configured in the CI/CD environment

### Running a Password Retrieval Job

1. Navigate to the GitLab CI/CD interface for this project
2. Find and select the "retrieve_vm_passwords" job
3. Click "Run" to initiate the job
4. (Optional) Set the following CI/CD variables to customize execution:
   - `CI_TARGET_HOST`: Specify a single host or comma-separated list of hosts (defaults to all hosts in inventory)
   - `CI_TARGET_USER`: Specify the target user account (defaults to "osadmin")
   - `CAV_ID_TENANT`: Tenant ID used for path construction in Vault

### Output
The job will display:
- List of passwords (if `display_password=true` is set)
- Summary of successful and failed password retrievals
- Total count of processed hosts

## Security Considerations

- Passwords are only displayed in CI/CD output when explicitly requested
- Authentication with Vault uses short-lived tokens
- SSH private keys are securely retrieved from Vault and not stored persistently
- The job executes in an isolated runner environment

## Path Structure

Vault paths follow this pattern:
```
prj_${CI_PROJECT_ROOT_NAMESPACE}/CAV/${CAV_ID_TENANT}/VMs/${VM_NAME}/users_system/${USERNAME}:password
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ANSIBLE_ROOT` | Location of Ansible files | `${CI_PROJECT_DIR}/ansible` |
| `VAULT_ROOT_PATH` | Base path in Vault | `prj_${CI_PROJECT_ROOT_NAMESPACE}` |
| `TF_VAR_CAV_ID_TENANT` | Tenant ID | Set from `CAV_ID_TENANT` |
| `TARGET_USER` | Target user account | `osadmin` (can be overridden with `CI_TARGET_USER`) |
| `TARGET_HOST` | List of target hosts | All hosts in inventory (can be overridden with `CI_TARGET_HOST`) |