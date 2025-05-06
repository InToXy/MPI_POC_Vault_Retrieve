# Technical Choices Justification

## Introduction

This document outlines the key technical decisions made during the development of the Vault Password Retrieval System and explains the rationale behind these choices.

## Core Technical Decisions

### 1. Using HashiCorp Vault for Credential Storage

**Challenge:** Securely storing and retrieving VM credentials in a multi-tenant environment with proper access controls.

**Solution:** HashiCorp Vault was chosen as the central credential store.

**Justification:**
- **Security:** Vault provides encryption at rest and in transit for all stored secrets
- **Access Control:** Granular permission system allows precise control over who can access which credentials
- **Auditability:** All access to secrets can be tracked and audited
- **API-driven:** Easy integration with automation tools like Ansible
- **Secret Rotation:** Built-in capabilities for credential rotation

### 2. GitLab CI/CD Pipeline for User Interface

**Challenge:** Providing a secure, user-friendly way to retrieve passwords without needing to install specialized tools.

**Solution:** Implemented a manual GitLab CI/CD job that users can trigger when they need password access.

**Justification:**
- **Accessibility:** No special client software needed beyond GitLab access
- **Familiarity:** Leverages existing GitLab infrastructure already used by the team
- **Authentication Reuse:** Takes advantage of existing user authentication and authorization in GitLab
- **Manual Trigger:** Prevents accidental password exposure from automated pipeline runs
- **Variable Support:** Allows customization through CI/CD variables without code changes

### 3. Ansible for Orchestration

**Challenge:** Creating a reliable, maintainable process for password retrieval across multiple hosts.

**Solution:** Ansible playbooks to orchestrate the password retrieval process.

**Justification:**
- **Declarative Approach:** Tasks clearly define what needs to happen, not how
- **Error Handling:** Built-in mechanisms for handling and reporting failures
- **Modularity:** Task separation allows for better organization and maintenance 
- **Community Modules:** Leveraging the `community.hashi_vault` collection for Vault integration
- **Idempotency:** Operations can be repeated safely if needed

### 4. Path Structure in Vault

**Challenge:** Organizing credentials in a way that is scalable and supports multi-tenancy.

**Solution:** Hierarchical path structure: `project/CAV/tenant/VMs/hostname/users_system/username`

**Justification:**
- **Tenant Isolation:** Clear separation between different tenant credentials
- **Logical Grouping:** Groups credentials by VM and then by user
- **Access Control Alignment:** Structure makes it easy to apply Vault policies at appropriate levels
- **Discoverability:** Intuitive structure makes it easier to locate credentials
- **Scalability:** Can accommodate additional credential types or resources in the future

### 5. Secure Authentication Flow

**Challenge:** Securely authenticating with Vault from CI/CD pipelines.

**Solution:** JWT-based authentication using GitLab's CI/CD token.

**Justification:**
- **No Hardcoded Secrets:** No long-lived credentials in the repository
- **Limited Scope:** Tokens are scoped to specific projects and roles
- **Short Lifetime:** Reduces risk of credential compromise
- **GitLab Integration:** Uses built-in GitLab functionality for ID token generation

### 6. Parameterized Target Selection

**Challenge:** Allowing flexible selection of target hosts and users without code changes.

**Solution:** CI/CD variables and playbook parameters for target selection.

**Justification:**
- **Runtime Configuration:** Allows users to specify targets at execution time
- **Defaults:** Sensible defaults reduce input required for common operations
- **Inventory Integration:** Can leverage host inventory when needed
- **Flexibility:** Supports both single-host and multi-host operations

### 7. Controlled Password Display

**Challenge:** Balancing security concerns with usability when displaying passwords.

**Solution:** Optional password display controlled by a parameter.

**Justification:**
- **Default Security:** Passwords are hidden by default
- **Explicit Opt-in:** Users must explicitly request password display
- **Job Logs Control:** Takes advantage of GitLab's job log access controls
- **Success Confirmation:** Always confirms successful retrieval, with or without showing the actual password

## Implementation Details

### Using Block/Rescue Pattern for Error Handling

**Challenge:** Gracefully handling failures during password retrieval.

**Solution:** Ansible's block/rescue pattern to catch and process errors.

**Justification:**
- **Graceful Degradation:** Allows processing to continue even if some hosts fail
- **Error Tracking:** Maintains lists of both successful and failed hosts
- **Comprehensive Summary:** Provides users with clear information about what succeeded and what failed
- **No Premature Termination:** Prevents a single host failure from stopping the entire process

### Centralized Success/Failure Tracking

**Challenge:** Providing users with clear feedback about the operation's results.

**Solution:** Centralized lists tracking successful and failed operations.

**Justification:**
- **Consolidated Reporting:** All results available in one place at the end of execution
- **Clear Metrics:** Provides counts and percentages for success/failure
- **Actionable Information:** Failed hosts are clearly identified for follow-up
- **Consistent Experience:** Standardized reporting regardless of which hosts were targeted