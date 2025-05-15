# Technical Project Justification

## Introduction

This document details the technical and architectural choices of our Vault password management system, including secure retrieval and deletion of secrets.

## Main Technical Choices

### 1. Global Architecture

#### HashiCorp Vault
- **Solution Choice**:
  - Centralized secrets management
  - Native JWT token support
  - Proven security model
  - Standardized REST API

- **Data Organization**:
  - Clear hierarchical structure
  - Tenant separation
  - Environment isolation
  - Standardized paths

### 2. Ansible as Orchestration Tool

#### Key Advantages
- **Modularity**: 
  - Task organization
  - Responsibility separation
  - Simplified maintenance

- **Error Handling**: 
  - Robust try/rescue blocks
  - Operation traceability

#### Code Structure
- **Specialized Playbooks**: 
  - Password retrieval
  - Secret deletion
  - Access configuration

### 3. GitLab CI/CD Integration

#### Pipeline Design
- **Distinct Stages**:
  - Parameter validation
  - Operation execution

- **Security**:
  - Protected environment variables
  - Temporary tokens
  - Restricted access

### 4. Artifact Management

#### CSV Format
- **Standardization**: 
  - Simple and documented structure
  - Maximum compatibility
  - No complex escaping

#### Data Protection
- **Encryption**:
  - AES-256 for ZIPs
  - Cryptographic password generation
  - OpenSSL for security

- **Temporary Storage**:
  - Restrictive Unix permissions (0600)
  - Automatic cleanup
  - Data isolation

### 5. Process Security

#### Secret Retrieval
- **Authentication**:
  - JWT tokens

- **Secure Export**:
  - Password-protected ZIP
  - Password stored in Vault
  - Limited lifetime

#### Secret Deletion
- **Two-Phase Process**:
  - Preliminary validation
  - Explicit confirmation required

## Technical Considerations

### Performance
- API request optimization

### Maintainability
- Comprehensive documentation
- Modular code

### Security
- **Data Protection**:
  - Encryption
  - Key rotation
  - Systematic cleanup

- **Audit**:
  - Precise timestamping

### Compliance
- Secure protocols
- Complete technical documentation