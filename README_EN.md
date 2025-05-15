# Vault Password Retrieval and deleting System

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[Version française](README.md)

## Overview | Overview

Secure system for retrieving and deleting VM passwords stored in HashiCorp Vault via GitLab CI/CD pipelines.

### Key Features

- Secure credential retrieval from Vault
- Automatic ZIP password generation via OpenSSL
- Secure storage of ZIP passwords in Vault
- GitLab CI/CD integration for simplified access
- Flexible targeting of hosts and users
- Detailed success/failure reports
- Secure export in CSV/ZIP format
- Secure secret deletion with confirmation

### Export Security

1. **ZIP Password Generation**
   - Automatic generation via `openssl rand -base64 32`
   - Unique for each execution
   - Timestamp format: `DD-MM-YYYY_HHhMM`

2. **Password Storage**
   - Automatically stored in Vault
   - Path: `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/Vault_Password_Retrieval_System/`
   - Secret name: `password_[DATE]_[TIME]` (ex: `password_14-05-2025_15h30`)

### Supported Actions

1. **Password Retrieval** (`ACTION=retrieve`)
   - Default action
   - Generates protected ZIP
   - Stores password in Vault
   - Creates detailed report

2. **Secret Deletion** (`ACTION=delete`)
   - Two-step process:
     1. First execution: display items to delete
     2. Confirmation via `CONFIRM_DELETE=true`
   - Detailed deletion report
   - Multi-host support

## Prerequisites

- GitLab access with CI/CD execution rights
- Vault instance configured with appropriate paths and policies
- Configured target VM inventory

## Configurable Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CAV_ID_TENANT` | Tenant ID in Vault | `cav01ev01ocb0006023` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `CI_TARGET_USER` | Target user account | `osadmin` |
| `CI_TARGET_HOST` | Target host(s) | All inventory hosts |
| `ACTION` | Operation type (`retrieve`/`delete`) | `retrieve` |
| `CONFIRM_DELETE` | Deletion confirmation | `false` |

## Usage Guide

### Pipeline Execution

1. **Access Pipeline**
   - Go to GitLab > Project > Build > Pipelines
   - Click "New Pipeline" at top right

2. **Variable Configuration**
   - `ACTION`: Choose operation
     - `retrieve`: Password retrieval (default)
     - `delete`: Secret deletion
   - `CI_TARGET_USER`: Specify user (default: osadmin)
   - `CI_TARGET_HOST`: Specify machine(s)
     - Format: `host1,host2,host3` for multiple machines
     - Leave empty for all hosts

3. **Uses**

   **For Retrieval (`ACTION=retrieve`):**
   - Launch pipeline
   - Wait for execution to complete
   - Download ZIP from artifacts
   - Retrieve password from Vault (path detailed below)

   **For Deletion (`ACTION=delete`):**
   - First execution: leave `CONFIRM_DELETE=false`
   - Check items to delete in logs
   - Relaunch with `CONFIRM_DELETE=true` to confirm

### File Location

1. **ZIP with Passwords**
   - Available in pipeline artifacts
   - Expires after 1 day

2. **ZIP Password**
   - Stored in Vault
   - Path: `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/Vault_Password_Retrieval_System/`
   - Format: `password_DD-MM-YYYY_HHhMM`

## Key Security Points

### Data Protection
- Automatic ZIP password generation via OpenSSL
- Secure password storage in Vault

## Detailed Documentation

- [Technical Justification](docs/technical_justification_en.md) - Technical choices and architecture explanations
- [Detailed Project Documentation](docs/project_documentation_en.md) - Detailed usage and configuration guide

## Project Structure

```
├── .gitlab-ci.yml              # CI/CD pipeline configuration
├── ansible/
│   ├── ansible.cfg                   # Ansible configuration
│   ├── main_vault_retrieve.yml       # Main retrieval playbook
│   ├── retrieve_password_for_host.yml # Per-host retrieval module
│   ├── delete_vault_secret.yml       # Deletion playbook
│   ├── delete_user_from_host.yml     # Per-host deletion module
│   └── setup_vault_password.yml      # ZIP password configuration
├── docs/
│   ├── project_documentation.md      # Detailed documentation (FR)
│   ├── project_documentation_en.md   # Detailed documentation (EN)
│   ├── technical_justification.md    # Technical justification (FR)
│   ├── technical_justification_en.md # Technical justification (EN)
│   └── schema_fonctionnel.png       # Functional diagram
├── README.md                   # Main documentation (FR)
└── README_EN.md               # Main documentation (EN)
```
## Flow-chart

![Schéma Fonctionnel](docs/Flow-chart.png)

