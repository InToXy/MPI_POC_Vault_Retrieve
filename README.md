# Vault Password Retrieval System

A secure system for retrieving VM credentials stored in HashiCorp Vault using GitLab CI/CD pipelines.

## Project Overview

This project provides a secure, automated solution for retrieving virtual machine passwords stored in HashiCorp Vault. It addresses the challenge of securely accessing credentials while maintaining proper access controls and auditability.

### Key Features

- Secure credential retrieval from HashiCorp Vault
- GitLab CI/CD integration for easy access
- Flexible targeting of specific hosts and users
- Comprehensive success/failure reporting
- Optional password display with secure defaults

## Architecture

The system integrates three main components:
1. **GitLab CI/CD**: Provides the execution environment and interface
2. **HashiCorp Vault**: Secures and stores all credentials
3. **Ansible**: Orchestrates the password retrieval process

## Getting Started

### Prerequisites

- GitLab access with permissions to run CI/CD jobs
- HashiCorp Vault instance configured with appropriate paths and policies
- Target VM inventory configured

### Usage

1. Navigate to the GitLab CI/CD interface
2. Find and select the "retrieve_vm_passwords" job
3. Click "Run" to initiate the job
4. (Optional) Set custom CI/CD variables:
   - `CI_TARGET_HOST`: Specific host(s) to target
   - `CI_TARGET_USER`: Specific user to target

### Configuration

The system supports several configuration options:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `CAV_ID_TENANT` | Tenant ID used in Vault path | Required |
| `CI_TARGET_HOST` | Host(s) to target | All hosts in inventory |
| `CI_TARGET_USER` | User account to retrieve password for | "osadmin" |
| `display_password` | Whether to show passwords in output | "false" |

## Project Structure

```
├── .gitlab-ci.yml         # CI/CD pipeline configuration
├── ansible/
│   ├── main_vault_retrieve.yml       # Main playbook for password retrieval
│   └── retrieve_password_for_host.yml # Host-specific password retrieval tasks
└── README.md              # Project documentation
```

## Security Considerations

- Passwords are hidden by default and only displayed when explicitly requested
- Authentication uses short-lived tokens with limited scope
- All operations are logged in GitLab CI/CD for audit purposes
- SSH private keys are retrieved from Vault and stored only in memory

## Contributing

To contribute to this project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a merge request

## Documentation

For more detailed information, see:
- [Project Documentation](./docs/project_documentation.md)
- [Technical Choices Justification](./docs/technical_justification.md)
