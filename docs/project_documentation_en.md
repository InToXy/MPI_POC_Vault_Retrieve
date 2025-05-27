# Detailed Documentation - Vault Password Management System

## Overview

Secure system for retrieving and deleting VM passwords stored in HashiCorp Vault, using GitLab CI/CD pipelines and modular Ansible roles.

### Technical Architecture

1. **Main Components**
   - HashiCorp Vault: 
     * Secure secret storage
     * Fine-grained JWT access control
     * Supported version: ≥ 1.12.0
     * Token and JWT authentication
   - GitLab CI/CD: 
     * Pipeline orchestration
     * Artifacts management
     * Validation stages
     * Secure environment variables
   - Ansible: 
     * Automation and modular roles
     * Community.hashi_vault collection
     * Idempotent operations management
     * Jinja2 templates for reports
   - OpenSSL: 
     * Cryptographic ZIP password generation
     * Algorithms: AES-256-CBC
     * Key length: 256 bits
     * Output format: Base64

2. **Role Structure**
   ```
   vault_password_manager/
   ├── tasks/
   │   ├── main.yml                    # Entry point, action management
   │   ├── main_vault_retrieve.yml     # Retrieval orchestration
   │   ├── main_vault_delete.yml       # Deletion orchestration
   │   ├── main_vault_check_delete.yml # Pre-deletion verification
   │   ├── retrieve_password_for_host.yml  # Per-host retrieval
   │   ├── delete_password_for_host.yml    # Per-host deletion
   │   ├── check_users_for_host.yml        # Per-host verification
   │   └── setup_zip_password.yml          # ZIP and password management
   └── defaults/
       └── main.yml                    # Role default variables
   ```

### Detailed Features

1. **Password Retrieval**
   - Automated process in multiple steps:
     1. Vault Authentication (JWT)
     2. Access rights verification
     3. ZIP password generation (OpenSSL)
     4. Secrets retrieval
     5. Secure CSV export
     6. Encrypted ZIP creation
     7. ZIP password storage in Vault
     8. Temporary files cleanup

2. **Secret Deletion**
   - Secure process in two stages:
     * Stage 1: Verification
       1. Existing secrets scan
       2. Detailed report generation
       3. Potential impacts list
     * Stage 2: Deletion
       1. Manual confirmation required
       2. Secure deletion
       3. Detailed final report

### Detailed Configuration

1. **GitLab CI/CD Variables**

   **Mandatory:**
   | Variable | Description | Example |
   |----------|-------------|---------|
   | `CAV_ID_TENANT` | Tenant ID | `cav01ev01ocb0006023` |

   **Optional:**
   | Variable | Description | Default |
   |----------|-------------|---------|
   | `CI_TARGET_USER` | Users | `osadmin` |
   | `CI_TARGET_HOST` | Target hosts | `all` |
   | `CI_TARGET_GROUP` | Groups | `all` |
   | `ACTION` | Operation | `retrieve` |

### Detailed Usage Guide

1. **Password Retrieval**
   ```bash
   # Via GitLab CI/CD interface
   1. Access the pipeline
   2. Select ACTION=retrieve
   3. Specify targets (hosts/groups/users)
   4. Launch pipeline
   5. Retrieve ZIP artifact from pipeline results
   6. Get ZIP password from Vault
   ```

2. **Secret Deletion (2-step process)**
   ```bash
   # Step 1: Verification
   1. Access the pipeline
   2. Select ACTION=delete
   3. Specify targets (hosts/groups/users)
   4. Launch pipeline
   5. Review the automatic verification report listing:
      - Secrets found per host
      - Affected users
      - Total secrets to delete

   # Step 2: Confirmation
   6. Pipeline automatically stops at confirmation step
   7. Review report one last time
   8. Click "Play" button on deletion step to confirm
   9. Check final deletion report:
      - Number of successful deletions
      - Number of secrets not found
      - List of any errors
   ```

### Security and Compliance

1. **Data Protection**
   - JWT authentication with Vault
   - AES-256 ZIP encryption
   - Restrictive permissions (0600)
   - Automatic cleanup
   - Complete access audit

2. **Best Practices**
   - Least privilege principle
   - Task isolation
   - Multi-level validation
   - Complete traceability
   - Comprehensive documentation

### Reports and Logs

1. **Export Format**
   ```csv
   hostname,username,password
   host1,user1,xxxxx
   host2,user2,xxxxx
   ```

2. **Deletion Reports**
   - Success/failure count
   - Detailed list by host
   - Operation timestamps
   - Affected users

### Maintenance and Support

1. **Dependencies**
   - HashiCorp Vault
   - GitLab Enterprise/Community
   - Ansible Core ≥ 2.12
   - Python ≥ 3.8
   - OpenSSL ≥ 1.1.1

2. **Troubleshooting**
   - Detailed logs in GitLab
   - Vault operations tracking
   - Explicit error messages
   - Common cases documentation

### Detailed Technical Processes

1. **ZIP Password Generation**
   ```bash
   # OpenSSL command used
   openssl rand -base64 32 | cut -c1-20
   ```

2. **CSV File Format**
   ```csv
   hostname,username,password
   host1.domain.com,user1,xxxxx
   # Separator: comma (,)
   # Encoding: UTF-8
   # BOM: No
   ```

3. **Vault Path Structure**
   ```
   ${VAULT_ROOT_PATH}/
   ├── CAV/
   │   └── ${CAV_ID_TENANT}/
   │       ├── VMs/
   │       │   └── ${VM_NAME}/
   │       │       └── users_system/
   │       │           └── ${USERNAME}
   │       └── Vault_Password_Retrieval_System/
   │           └── password_${TIMESTAMP}
   ```

4. **Security Mechanisms**
   - File permissions:
     * Temporary CSV: 0600
     * ZIP: 0644
     * SSH keys: 0400
   - Cleanup:
     * Immediate post-export deletion
     * Force with `shred -u`
     * Existence verification