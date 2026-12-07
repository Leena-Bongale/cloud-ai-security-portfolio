# Lab 02 - Conditional Access, MFA and Zero Trust

| Field | Detail |
|-------|--------|
| Date | December 07 2026 |
| Status | Explored (policy creation blocked by licensing) |
| SC-500 skills area | Identity and access security (confirm against the skills measured list on Microsoft Learn) |
| Licensing needed | Microsoft Entra ID Premium to create and enforce Conditional Access policies |

## Objective

Understand how Microsoft Entra implements Zero Trust through authentication methods, Multi-Factor Authentication (MFA), and Conditional Access.

Key concepts explored:

- Authentication Methods
- MFA
- Conditional Access
- Zero Trust Principles
- Identity Security

## Scope

**Configured**

- Security groups (carried over from Lab 01)

**Inspected only**

- Conditional Access overview
- Authentication methods for a user

**Validated**

- Conditional Access licensing requirements
- Authentication method administration options

**Not done, and why**

- Creating a Conditional Access policy. Microsoft Entra ID Premium licensing is required, and it was not available in this tenant.

## Conditional Access Overview

![Conditional Access Overview](screenshots/conditional-access-overview.PNG)

**Figure 1.** Microsoft Entra Conditional Access Overview. Conditional Access is Microsoft's policy engine for implementing Zero Trust principles by evaluating conditions and enforcing security controls before granting access.

### Security Observation

Conditional Access evaluates access requests based on a combination of conditions and controls.

Examples of conditions include:

- User location
- Device state
- Application being accessed
- User or sign-in risk

Controls may include:

- Multi-Factor Authentication (MFA)
- Device Compliance
- Session Restrictions
- Access Blocking

### Licensing Note

The Conditional Access portal indicates that Microsoft Entra ID Premium licensing is required for creating and enforcing Conditional Access policies. This highlights the dependency between advanced identity security capabilities and Entra licensing tiers.

### Learning Outcome

This exercise introduced Conditional Access as a core Zero Trust capability within Microsoft Entra. Conditional Access enables organizations to make dynamic access decisions based on risk, user context, and security requirements.

## Authentication Methods

![Authentication Methods](screenshots/authentication-methods.PNG)

**Figure 2.** User authentication methods page in Microsoft Entra ID, reviewed in this lab. Authentication methods determine how users verify their identities and provide the foundation for Multi-Factor Authentication (MFA) enforcement.

### Security Observation

Authentication methods are a critical component of identity security.

Microsoft Entra supports multiple verification mechanisms including:

- Microsoft Authenticator
- SMS
- Voice Calls
- FIDO2 Security Keys
- Passwordless Authentication

Administrative actions available from this screen include:

- Reset Password
- Require MFA Re-registration
- Revoke Active Sessions

These controls are commonly used during incident response and account recovery activities.

### Learning Outcome

This exercise demonstrated how authentication methods are managed at the user level within Microsoft Entra ID. Authentication methods serve as a prerequisite for implementing Zero Trust controls such as Multi-Factor Authentication and Conditional Access.

## Zero Trust Principles

### Zero Trust Access Flow

```mermaid
flowchart TD

User["User Login"]
CA["Conditional Access"]
MFA["Multi-Factor Authentication"]

Access["Access Granted"]
Block["Access Blocked"]

User --> CA
CA --> MFA

MFA --> Access
CA --> Block
```

Microsoft's Zero Trust model is based on:

- Verify Explicitly
- Use Least Privilege
- Assume Breach

### Verify Explicitly

Every access request should be validated.

Examples:

- User identity
- Location
- Device
- Risk level

### Least Privilege

Users should receive only the permissions necessary to perform their responsibilities.

### Assume Breach

Organizations should operate under the assumption that attackers will eventually gain access to systems.

## Architect Takeaway

Conditional Access serves as Microsoft's primary policy enforcement engine for implementing Zero Trust.

Rather than granting access solely based on a successful username and password authentication, Conditional Access evaluates multiple signals before making an access decision.

Examples include:

- User identity
- Location
- Device state
- Sign-in risk
- Authentication strength

Based on organizational policy, Conditional Access can:

- Grant access
- Require Multi-Factor Authentication
- Restrict sessions
- Block access entirely

This capability helps organizations reduce risk while maintaining secure access to cloud resources.

## Security Reflection

Traditional security trusted users after login.

Zero Trust assumes trust must be continuously evaluated.

Conditional Access is one of Microsoft's primary mechanisms for implementing Zero Trust principles.

## Security Findings and Recommendations

| Finding | Risk Consideration | Recommendation |
|----------|----------|----------|
| Conditional Access policies cannot be created without Entra ID Premium | Risk-based and context-based access decisions cannot be enforced in this tenant | Evaluate Premium licensing or a trial before implementing, and document the licensing dependency in the control design |
| The only user is a Global Administrator | A single privileged account without strong authentication is a high-impact target | Confirm MFA is enforced for the administrator account (for example through security defaults) until Conditional Access is available |
| SMS and voice calls are available as verification methods | These methods are generally considered weaker than app-based or phishing-resistant methods | Prefer Microsoft Authenticator, FIDO2 keys, or passwordless sign-in, and consider restricting SMS and voice |
| Session revocation and MFA re-registration are available to administrators | These actions are powerful during incident response and could be misused | Limit who can perform them, log their use, and include them in incident response procedures |

## Governance Notes

- **Policy or standard this supports:** Authentication and access control standards, including MFA requirements for privileged and remote access.
- **Who should own it:** The identity or security team owns the control design. The risk or governance function confirms it matches policy.
- **How an auditor would verify it:** Review the enabled authentication methods, confirm MFA coverage for privileged accounts, and sample sign-in logs and policy settings.

## Limitations

- No Conditional Access policy was created or tested because of licensing, so enforcement behaviour is described, not demonstrated.
- Single-user learning tenant, not a production environment.

## Conclusion

This lab explored Microsoft Entra's identity protection capabilities through Authentication Methods and Conditional Access.

Key takeaways include:

- Authentication methods are foundational to identity security.
- MFA provides an additional layer of defense beyond passwords.
- Conditional Access enables dynamic access decisions based on risk and context.
- Zero Trust assumes that trust must be continuously evaluated rather than implicitly granted.

These concepts form the foundation for advanced identity governance and privileged access controls explored in subsequent labs.
