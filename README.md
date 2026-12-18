# Identity-Provisioning-and-Employee-Onboarding
# Enterprise Identity Provisioning and Employee Onboarding

## 1. Project Overview

This project demonstrates the implementation of a structured employee onboarding process across multiple enterprise systems at Halisans Technologies.

As part of the Identity and Access Management (IAM) team, I was responsible for processing employee onboarding requests, provisioning digital identities, assigning role-based access, validating permissions and maintaining provisioning records in accordance with organizational security requirements.

## 2. Project Objectives

- Implement a standardized employee onboarding process.
- Provision user identities across enterprise applications.
- Implement Role-Based Access Control (RBAC).
- Enforce the principle of least privilege.
- Implement secure authentication and MFA where supported.
- Maintain access provisioning and authorization records.
- Ensure compliance with organizational access control policies.
- Process onboarding requests within established SLAs.

## 3. Enterprise Tools and Technologies

| Tool | Purpose |
|---|---|
| Jira Service Management | Service request and ticket management |
| Zoho Mail | Corporate email provisioning |
| Microsoft Entra ID | Identity and access management |
| Microsoft Defender | Endpoint security and threat management |
| Microsoft Sentinel | Security monitoring and incident management |
| Qualys VMDR | Vulnerability management |
| Action1 | Endpoint and patch management |

## 4. Employee Onboarding Workflow

```mermaid
flowchart TD
    A[HR Raises Onboarding Ticket] --> B[IAM Reviews Request]
    B --> C{Access Approved?}
    C -->|No| D[Request Approval]
    D --> C
    C -->|Yes| E[Provision Corporate Identity]
    E --> F[Assign Role-Based Access]
    F --> G[Configure Authentication]
    G --> H[Validate Accounts and Permissions]
    H --> I{Validation Successful?}
    I -->|No| J[Resolve Provisioning Issues]
    J --> H
    I -->|Yes| K[Update Provisioning Register]
    K --> L[Notify Employee]
    L --> M[Close Jira Ticket]
```

## 5. Implementation

### 5.1 Access Request Management

- Received employee onboarding requests through Jira.
- Reviewed employee information and assigned department.
- Identified required enterprise applications.
- Verified access authorization.
- Confirmed applicable onboarding SLAs.

### 5.2 Corporate Email Provisioning — Zoho Mail

- Created corporate email accounts.
- Applied organizational email naming conventions.
- Assigned appropriate email groups.
- Configured initial authentication requirements.
- Validated successful account activation.

### 5.3 Jira Service Management

- Created employee customer portal accounts.
- Assigned appropriate portal access.
- Validated access to authorized service requests.
- Confirmed that employees could submit support tickets.

### 5.4 Microsoft Entra ID

- Created employee identities.
- Assigned department-based security groups.
- Assigned required application access and licenses where applicable.
- Configured authentication requirements.
- Verified MFA registration where required.
- Validated successful user sign-in.

### 5.5 Microsoft Defender

- Assigned authorized security roles.
- Restricted access according to job responsibilities.
- Validated access to permitted security alerts and incidents.
- Verified that unauthorized administrative functions were restricted.

### 5.6 Microsoft Sentinel

- Assigned appropriate Azure RBAC roles.
- Granted access to authorized Sentinel resources.
- Validated access to security incidents and monitoring functions.
- Restricted unauthorized configuration changes.

### 5.7 Qualys VMDR

- Provisioned authorized user accounts.
- Assigned appropriate vulnerability management roles.
- Restricted access according to assigned asset scope.
- Validated access to vulnerability dashboards and reports.

### 5.8 Action1

- Provisioned authorized user accounts.
- Assigned appropriate endpoint management permissions.
- Restricted unauthorized patch deployment and remediation activities.
- Validated effective access permissions.

