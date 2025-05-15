# Vault Password Retrieval and deleting System - Detailed Documentation

## Overview

Secure system for retrieving and deleting VM passwords stored in HashiCorp Vault via GitLab CI/CD pipelines. This solution enables centralized and secure management of system credentials.

### Key Features

- **Secure Credential Retrieval**
  - Strong authentication via Vault JWT
  - Fine-grained permissions management
  - Complete access traceability

- **Automated Password Management**
  - Cryptographic generation via OpenSSL
  - Standardized format for all exports
  - Automatic rotation of temporary keys

- **GitLab CI/CD Integration**
  - Simplified user interface
  - Rights management via GitLab
  - Action traceability via pipelines

- **Enhanced Security**
  - Sensitive data encryption
  - Automatic cleanup of temporary files

### Export Security

1. **ZIP Password Generation**
   - Using OpenSSL for secure cryptographic generation
   - Base64 encoding for compatibility
   - Fixed length of 32 characters
   - European format timestamp (Paris timezone)

2. **Storage and Management**
   - Hierarchical architecture in Vault
   - Standardized and documented paths
   - Automatic expiration of temporary data
   - Unified naming format: `password_DD-MM-YYYY_HHhMM`

### Detailed Actions

1. **Password Retrieval** (`ACTION=retrieve`)
   - Default action for enhanced security
   - Multi-step process:
     1. Authentication and rights validation
     2. ZIP password generation
     3. Secure storage in Vault
     4. Secrets retrieval
     5. CSV format export
     6. ZIP encryption
     7. Automatic cleanup

2. **Secret Deletion** (`ACTION=delete`)
   - Secure two-phase process:
     1. Validation Phase
        - Display items to delete
        - Rights verification
        - Required confirmation
     2. Execution Phase
        - Secret deletion
        - Detailed report

## Detailed Configuration

### 1. Mandatory GitLab CI/CD Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `CAV_ID_TENANT` | Unique tenant identifier in Vault | `cav01ev01ocb0006023` |

### 2. Optional Variables and Behavior

| Variable | Description | Default | Accepted Format |
|----------|-------------|---------|----------------|
| `CI_TARGET_USER` | Target user account | `osadmin` | `[a-z_][a-z0-9_-]*[$]?` |
| `CI_TARGET_HOST` | Target host(s) | All hosts | `host1,host2,host3` |
| `ACTION` | Operation type | `retrieve` | `retrieve`/`delete` |
| `CONFIRM_DELETE` | Deletion confirmation | `false` | `true`/`false` |

## Detailed Usage Guide

### Pipeline Execution

1. **Access and Configuration**
   - Navigation: GitLab > Project > Build > Pipelines
   - Click "New Pipeline"
   - "Variables" section:
     - Add required variables
     - Respect specified formats

2. **Variable Configuration**
   - Possible values for `ACTION`:
     - `retrieve`: Retrieval mode (default)
     - `delete`: Deletion mode
   - Multiple hosts format:
     ```
     host1,host2,host3
     ```
   - Automatic format validation

3. **Detailed Workflow**

   **For Retrieval:**
   1. Launch `retrieve_vm_passwords` pipeline
   2. Monitor execution in GitLab interface
   3. Download ZIP from "Job Artifacts"
   4. Retrieve password from Vault:
      - Path: `${VAULT_ROOT_PATH}/CAV/${CAV_ID_TENANT}/...`
      - Format: `password_DD-MM-YYYY_HHhMM`

   **For Deletion:**
   1. First launch with `CONFIRM_DELETE=false`
   2. Check listed items
   3. Second launch with `CONFIRM_DELETE=true`
   4. Validate deletion report

### Output File Format

**Standardized CSV Structure:**
```csv
hostname,username,password
server1.domain.com,osadmin,PasswordHash1
server2.domain.com,osadmin,PasswordHash2
```

**Characteristics:**
- UTF-8 encoding
- Comma separator
- No value escaping
- One line per credential

## Vault Path Structure

**Complete Hierarchy:**
```
${VAULT_ROOT_PATH}/
└── CAV/
    └── ${CAV_ID_TENANT}/
        └── VMs/
            └── ${VM_NAME}/
                └── users_system/
                    └── ${USERNAME}
```

## Security and Audit

### Data Protection
- AES-256 encryption for ZIPs
- Password storage in Vault only
- Restrictive file permissions (0600)
- Automatic temporary data cleanup

### Compliance
- Secure secrets management
- Secure deletion protocol
- Complete process documentation