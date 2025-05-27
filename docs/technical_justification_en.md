# Technical Project Justification

## Introduction

This document details the technical choices made for developing the password retrieval and deletion system in Vault, taking into account existing constraints.

## Technical Choices

### 1. Using Ansible with Roles

#### Why Ansible?
- **Modularity and Maintainability**: 
  - Organization in distinct roles for better readability
  - Separation of responsibilities by specific tasks
  - Easy maintenance and code evolution
  - Standardized and documented structure

- **Native Integration**:
  - Community.hashi_vault module available
  - Efficient sequential task management

### 2. Export Security

#### Encrypted ZIP Format
- **Justification**:
  - Double layer protection:
    * Password-protected ZIP
    * Password stored in Vault
  - Ease of use for end users
  - Standard format compatible with all systems

- **Advantages**:
  - Automatic deletion of temporary files
  - Isolation of sensitive data
  - Access traceability via Vault
  - Lightweight and efficient solution

### 3. Two-Stage Deletion Pipeline

#### Why This Architecture?
- **Operational Security**:
  - Prevention of accidental deletions
  - Mandatory human validation
  - Detailed report before confirmation
  - Possibility of cancellation

- **Process Advantages**:
  1. Verification Stage:
     - Exhaustive list of secrets to delete
     - Impact assessment
     - No effective modification
  
  2. Deletion Stage:
     - Explicit confirmation required
     - Clearly identified irreversible operation
     - Detailed final report

## Impact of Technical Choices

### Benefits
1. **Maintenance**:
   - Modular and reusable code
   - Integrated documentation
   - Clear and scalable structure

2. **Security**:
   - Protection of exported data
   - Secure deletion process
   - Operation traceability

3. **User Experience**:
   - Familiar GitLab CI/CD interface
   - Clear and documented process
   - Detailed reports at each step

### Accepted Limitations
- Dependency on existing Vault infrastructure
- Need for GitLab access
- Temporary storage of passwords in ZIP