# Tenant Overview
![Tenant Overview](screenshots/tenant-overview-redacted.PNG)

**Figure 1.** Microsoft Entra tenant overview after initial identity configuration. The tenant contains a Global Administrator account and three security groups created for subsequent SC-500 identity and access management exercises. No devices or enterprise applications have been onboarded at this stage.

## Security Observation

The presence of a Global Administrator account highlights the importance of implementing:

- Multi-Factor Authentication (MFA)
- Conditional Access
- Privileged Identity Management (PIM)

The creation of security groups enables scalable identity management and supports future role assignments and Conditional Access targeting.

## Learning Outcome

This exercise introduced foundational Microsoft Entra concepts including tenants, users, security groups, and administrative roles. These objects form the basis for identity governance, Azure RBAC assignments, and Zero Trust access controls.

# Security Groups

![Security Groups](screenshots/tenant-groups-redacted.PNG)

**Figure 2.** Security groups created as part of the lab environment. These groups will be used later for role assignments, Conditional Access policies, and access management exercises.

## Groups Created

| Group Name | Purpose |
|------------|----------|
| Cloud-Security-Team | Cloud security administration and access control exercises |
| AI-Security-Team | AI security and governance exercises |
| Developers | Application and development access scenarios |

## Security Observation

Security groups simplify identity administration bys to be assigned to groups rather than individual users.

This approach:

- Reduces administrative overhead
- Improves consistency
- Supports Least Privilege
- Enhances auditability

## Learning Outcome

This exercise demonstrated how security groups can be used to organize identities and simplify future access management activities.

---



# Architecture Diagram - Microsoft Entra to Azure Resource Access

The following diagram illustrates the relationship between users, groups, Microsoft Entra directory roles, Azure RBAC, and Azure resources.

```mermaid
flowchart TD

    User["User<br/>Leena Bongale"]

    Groups["Security Groups<br/>Cloud-Security-Team<br/>AI-Security-Team<br/>Developers"]

    DirRoles["Microsoft Entra Directory Roles<br/>Global Administrator<br/>Security Administrator"]

    Subscription["Azure Subscription"]

    RBAC["Azure RBAC Roles<br/>Owner<br/>Contributor<br/>Reader"]

    Resources["Azure Resources<br/>Storage Accounts<br/>Key Vaults<br/>Virtual Machines"]

    User --> Groups

    User --> DirRoles

    Groups --> RBAC

    Subscription --> RBAC

    RBAC --> Resources
```

**Figure 3.** Microsoft Entra identities and groups can be assigned administrative permissions through Directory Roles and access permissions through Azure RBAC. Azure RBAC permissions are applied at a defined scope and inherited by resources within that scope.

## Architecture Observations

The diagram highlights two important concepts:

### Microsoft Entra Directory Roles

Directory roles provide administrative permissions within the Microsoft Entra tenant.

Examples include:

- Global Administrator
- Security Administrator
- User Administrator
- Conditional Access Administrator

These roles control identity and tenant administration.

### Azure RBAC Roles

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

### Key Difference

Directory Roles manage identities.

Azure RBAC manages Azure resources.

This distinction is a foundational concept for SC-500 and Cloud Security Architecture.

## Learning Outcome

This exercise helped establish a clear understanding of how Microsoft Entra identities interact with Azure resources through role assignments and access control mechanisms.
```
# Security Findings and Recommendations

| Finding | Recommendation |
|----------|-----------|
| Global Administrator account present | Protect using MFA and PIM |
| Security groups created | Use groups for role assignment and policy targeting |
| No device registrations | Review device onboarding strategy |
| No PIM configuration | Introduce Just-in-Time access where licensing permits |