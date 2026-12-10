# RBAC Overview

![RBAC Overview](screenshots/rbac-overview.PNG)

**Figure 1.** Azure Role-Based Access Control (RBAC) overview at the subscription scope. Azure RBAC provides authorization controls used to manage access to Azure resources through role assignments.

## Security Observation

Azure RBAC enables organizations to implement least-privilege access by granting permissions based on:

- Security Principals
- Role Assignments
- Azure Roles
- Scope

Permissions assigned at higher scopes inherit downward to child resources.

## Learning Outcome

This exercise introduced Azure RBAC as the authorization framework used to control access to Azure subscriptions, resource groups, and Azure resources.


# Role Assignments

![RBAC Overview](screenshots/role-assignments.PNG)

**Figure 2.** Azure RBAC role assignments showing how permissions are granted to security principals at a defined scope.

## Security Observation

Azure RBAC grants permissions through role assignments that connect:

- Security Principals
- Azure Roles
- Scope

Examples observed during this exercise include:

- Owner
- Security Administrator

The scope associated with a role assignment determines where permissions apply.

## Learning Outcome

This exercise demonstrated how Azure RBAC authorizes access through role assignments rather than direct resource ownership and reinforced the relationship between identity, permissions, and scope.
