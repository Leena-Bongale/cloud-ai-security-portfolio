# Lab 03 - Privileged Identity Management (PIM)

## Objective

Understand how Microsoft Entra Privileged Identity Management (PIM) supports privileged access governance and Zero Trust security principles.

Topics covered:

- Privileged Identity Management (PIM)
- Eligible Assignments
- Active Assignments
- Just-In-Time (JIT) Access
- Privileged Role Activation
- Least Privilege
- Identity Governance

---

## Lab Scope

This exercise focuses on understanding privileged access management within Microsoft Entra and the governance controls used to manage administrative privileges.

### Completed Activities

- Explored Privileged Identity Management capabilities
- Reviewed role eligibility concepts
- Reviewed role activation concepts
- Examined privileged role governance

### Future Implementation Activities

- Access Reviews
- Entitlement Management
- Lifecycle Workflows
- Administrative Units

The goal of this lab is to understand how privileged access should be managed and governed rather than maintaining standing administrative privileges.

---

## Validation Performed

The following checks were completed:

- Confirmed access to Microsoft Entra Privileged Identity Management (PIM) functionality.
- Reviewed available privileged role assignment options.
- Examined eligible versus active role concepts.
- Investigated administrative role activation workflow.
- Evaluated licensing requirements and limitations where applicable.

---

# Privileged Identity Management Overview

![PIM Overview](screenshots/pim-overview.PNG)

**Figure 1.** Microsoft Entra Privileged Identity Management overview showing governance controls available for privileged administrative roles.

## Security Observation

Administrative privileges represent one of the highest-value targets for attackers.

PIM reduces risk by:

- Limiting standing administrative access
- Supporting Just-In-Time privilege activation
- Requiring approval workflows
- Enforcing activation time limits
- Strengthening privileged access governance

## Learning Outcome

This exercise introduced Privileged Identity Management as a mechanism for reducing administrative risk and implementing Zero Trust access principles.

---

# Eligible vs Active Assignments

![Eligible vs Active Assignments](screenshots/eligible-vs-active.PNG)

**Figure 2.** Privileged Identity Management assignment view showing the available assignment categories, including eligible assignments, active assignments, and expired assignments.

## Security Observation

Microsoft Entra Privileged Identity Management distinguishes between multiple assignment models.

- Eligible Assignments
- Active Assignments
- Expired Assignments

This distinction enables organizations to reduce standing administrative privileges and implement Just-In-Time access controls.

The environment reviewed during this exercise contained no active PIM assignments at the time of inspection.

## Learning Outcome

This exercise demonstrated how Microsoft Entra categorizes privileged role assignments and highlighted the role of eligible assignments in supporting least-privilege administration.

## Licensing Observation

The portal indicates that Microsoft Entra ID P2 or Microsoft Entra ID Governance licensing is required to fully utilize Privileged Identity Management capabilities.

This highlights the dependency between advanced identity governance controls and Microsoft licensing tiers.

---

# Architecture Diagram - Privileged Role Activation Workflow

```mermaid
flowchart TD

    User["Administrator"]

    Eligible["Eligible Assignment"]

    Approval["Approval Workflow"]

    MFA["Additional Authentication"]

    Activation["Role Activation"]

    ActiveRole["Active Administrative Role"]

    Expiration["Role Expires"]

    User --> Eligible
    Eligible --> Approval
    Approval --> MFA
    MFA --> Activation
    Activation --> ActiveRole
    ActiveRole --> Expiration
```

**Figure 3.** Example privileged access workflow using Just-In-Time administrative access.

---

## Architecture Observations

The diagram highlights the distinction between standing access and governed privileged access.

### Traditional Model

Users receive permanent administrative privileges.

Risks include:

- Credential compromise
- Excessive access
- Insider threats

### PIM Model

Users become eligible for privileged roles and activate access only when required.

Benefits include:

- Reduced attack surface
- Improved accountability
- Better auditability
- Stronger governance

### Zero Trust Alignment

PIM supports Microsoft's Zero Trust principles by requiring verification and limiting privileged access duration.

---

## Learning Outcome

This exercise demonstrated how administrative privileges can be controlled through governance workflows rather than permanent assignments.

---

# Security Findings and Recommendations

| Finding | Risk Consideration | Recommendation |
|----------|----------|----------|
| Standing administrative access | Increased likelihood of privilege misuse or credential compromise | Implement eligible assignments where supported |
| Global Administrator roles | High-value attack target for threat actors | Minimize the number of Global Administrator assignments |
| Permanent role assignments | Violates least-privilege principles | Implement Just-In-Time activation workflows |
| Lack of approval controls | Reduced oversight of privilege escalation | Require approvals for high-impact administrative roles |

---

# Architect Takeaway

Privileged Identity Management is a foundational capability for implementing Zero Trust and least-privilege administration.

Rather than permanently assigning administrative privileges, organizations should ation necessary, and with appropriate governance controls.

This approach reduces attack surface, strengthens accountability, and supports enterprise security governance objectives.

---

# Key Takeaway

This lab established foundational privileged access governance concepts and demonstrated how Microsoft Entra Privileged Identity Management helps organizations reduce risk associated with standing administrative privileges.

The concepts explored in this lab provide the foundation for future exercises involving Identity Governance, Access Reviews, Administrative Units, and enterprise privilege management strategies.