# Vault Password Retrieval System

[![FR](https://img.shields.io/badge/Langue-FR-blue.svg)](README.md) [![EN](https://img.shields.io/badge/Language-EN-red.svg)](README_EN.md)

[Version française](README.md)

## Overview

A secure system for retrieving VM credentials stored in HashiCorp Vault using GitLab CI/CD pipelines.

### Key Features

- Secure credential retrieval from Vault
- GitLab CI/CD integration for easy access
- Flexible host and user targeting
- Detailed success/failure reporting
- Secure CSV/ZIP export

## Prerequisites

- GitLab access with CI/CD execution rights
- Configured Vault instance with appropriate paths and policies
- Configured target VM inventory

## Configurable Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CAV_ID_TENANT` | Vault tenant ID | `cav01ev01ocb0006023` |
| `ZIP_ENCRYPTION_PASSWORD` | ZIP password | `ComplexPassword123!` |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `TARGET_USER` | Target user account | `osadmin` |
| `TARGET_HOST` | Target host(s) | All hosts |

## Functional Diagram

![Functional diagram](docs/schema_fonctionnel.png)

The above diagram illustrates the complete workflow of the system:
- **System** (GitLab CI/CD): Pipeline and variables management
- **Storage** (HashiCorp Vault): Secure password storage
- **Process** (Ansible): Data orchestration and processing

### Workflow
1. User initiation
2. Vault authentication
3. Password retrieval
4. Secure file generation
5. Encrypted ZIP delivery

## Detailed Documentation

- [Technical Documentation](docs/technical_justification_en.md) - Technical choices and architecture explanations
- [User Guide](docs/project_documentation_en.md) - Detailed usage and configuration guide

## Project Structure

```
├── .gitlab-ci.yml              # CI/CD pipeline configuration
├── ansible/
│   ├── main_vault_retrieve.yml       # Main playbook
│   └── retrieve_password_for_host.yml # Per-host tasks
├── docs/
│   ├── project_documentation.md      # Detailed documentation
│   └── technical_justification.md    # Technical choices
└── README.md                   # Main documentation
```

## Security

- Password encryption in ZIP
- Strong authentication via Vault
- Automatic sensitive data cleanup


