# Lab 01 - Microsoft Entra ID Fundamentals

| Field | Detail |
|-------|--------|
| Date | December 07 2026 |
| Status | Completed |
| SC-500 skills area | Identity and access security (confirm against the skills measured list on Microsoft Learn) |
| Licensing needed | None beyond the base tenant for the steps performed |

## Objective

Understand foundational Microsoft Entra concepts including:

- Tenants
- Users
- Security Groups
- Directory Roles
- Azure RBAC concepts
- Identity Architecture

## Scope

This exercise focused on foundational Microsoft Entra tenant configuration, security group creation, and identity architecture.

**Configured**

- Security groups

**Inspected only**

- Tenant overview
- Directory roles

**Conceptual review only**

- Azure RBAC

**Not done in this lab (planned for later labs)**

- Conditional Access
- Privileged Identity Management (PIM)
- Access Reviews
- Identity Governance

The objective of this lab was to establish identity administration fundamentals rather than implement advanced security controls.

## Validation Performed

The following checks were completed:

- Confirmed the Microsoft Entra tenant was accessible.
- Verified the tenant contained one administrative user account.
- Verified three security groups were successfully created.
- Reviewed available directory roles.
- Confirmed no devices were registered at the time of the exercise.
- Confirmed no enterprise applications were onboarded at the time of the exercise.

## Tenant Overview

![Tenant Overview](screenshots/tenant-overview-redacted.PNG)

**Figure 1.** Microsoft Entra tenant overview after initial identity configuration. The tenant contains a Global Administrator account and three security groups created for subsequent SC-500 identity and access management exercises. No devices or enterprise applications have been onboarded at this stage.

### Security Observation

The presence of a Global Administrator account highlights the importance of implementing:

- Multi-Factor Authentication (MFA)
- Conditional Access
- Privileged Identity Management (PIM)

The creation of security groups enables scalable identity management and supports future role assignments and Conditional Access targeting.

### Learning Outcome

This exercise introduced foundational Microsoft Entra concepts including tenants, users, security groups, and administrative roles. These objects form the basis for identity governance, Azure RBAC assignments, and Zero Trust access controls.

## Security Groups

![Security Groups](screenshots/tenant-groups-redacted.PNG)

**Figure 2.** Security groups created as part of the lab environment. These groups will be used later for role assignments, Conditional Access policies, and access management exercises.

### Groups Created

| Group Name | Purpose |
|------------|----------|
| Cloud-Security-Team | Cloud security administration and access control exercises |
| AI-Security-Team | AI security and governance exercises |
| Developers | Application and development access scenarios |

### Security Observation

Security groups simplify identity administration by allowing permissions to be assigned to groups rather than individual users.

This approach:

- Reduces administrative overhead
- Improves consistency
- Supports Least Privilege
- Enhances auditability

### Learning Outcome

This exercise demonstrated how security groups can be used to organize identities and simplify future access management activities.

## Architecture Diagram - Microsoft Entra to Azure Resource Access

The following diagram illustrates the relationship between users, groups, Microsoft Entra directory roles, Azure RBAC, and Azure resources.

```mermaid
flowchart TD

    User["Users"]

    Group["Groups"]

    ServicePrincipal["Service Principals"]

    ManagedIdentity["Managed Identities"]

    SecurityPrincipal["Security Principals"]

    RoleAssignment["Role Assignment"]

    RBAC["Azure RBAC Role"]

    Scope["Azure Scope<br/>Management Group<br/>Subscription<br/>Resource Group"]

    Resource["Azure Resource"]

    User --> SecurityPrincipal
    Group --> SecurityPrincipal
    ServicePrincipal --> SecurityPrincipal
    ManagedIdentity --> SecurityPrincipal

    SecurityPrincipal --> RoleAssignment

    RoleAssignment --> RBAC

    RBAC --> Scope

    Scope --> Resource
```

**Figure 3.** Microsoft Entra identities can receive administrative permissions through Directory Roles and resource access permissions through Azure RBAC. Azure RBAC permissions are implemented through role assignments that connect a security principal to a role at a defined scope.

### Architecture Observations

The diagram highlights two important concepts:

#### Microsoft Entra Directory Roles

Directory roles provide administrative permissions within the Microsoft Entra tenant.

Examples include:

- Global Administrator
- Security Administrator
- User Administrator
- Conditional Access Administrator

These roles control identity and tenant administration.

#### Azure RBAC Roles

Role assignments can be granted to:

- Users
- Groups
- Service Principals
- Managed Identities

Azure RBAC permissions are applied at a defined scope and inherited by child resources.

Azure RBAC controls access to Azure resources.

Examples include:

- Owner
- Contributor
- Reader

These roles control access to:

- Resource Groups
- Key Vaults
- Storage Accounts
- Virtual Machines

#### Key Difference

Directory Roles manage identities.

Azure RBAC manages Azure resources.

This distinction is a foundational concept for SC-500 and Cloud Security Architecture.

### Learning Outcome

This exercise helped establish a clear understanding of how Microsoft Entra identities interact with Azure resources through role assignments and access control mechanisms.

## Security Findings and Recommendations

| Finding | Risk Consideration | Recommendation |
|----------|----------|----------|
| Global Administrator account present | Privileged accounts require strong protection and oversight | Enforce MFA, minimize standing Global Administrator assignments, and implement PIM where licensing permits |
| Security groups created | Group-based administration improves scalability and consistency | Use security groups for role assignments and Conditional Access targeting |
| No device registrations | Device-based access controls cannot currently be enforced | Define a device onboarding and compliance strategy before implementing device-based Conditional Access |
| No PIM configuration | Privileged access has not yet been configured for Just-in-Time activation through PIM in this lab environment | Evaluate licensing and implement eligible privileged assignments where supported |

## Governance Notes

- **Policy or standard this supports:** Least privilege and privileged access management.
- **Who should own it:** The identity or security team, with named owners for each privileged role and group.
- **How an auditor would verify it:** Review the number of Global Administrators, group membership, and role assignments against approved access requests.

## Limitations

- Single-user learning tenant with no devices or enterprise applications.
- Findings describe this lab environment and do not reflect a production environment.
