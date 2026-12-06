# Lab 02 - Conditional Access, MFA and Zero Trust

## Objective

Understand how Microsoft Entra implements Zero Trust through authentication methods, Multi-Factor Authentication (MFA), and Conditional Access.

Key concepts explored:

- Authentication Methods
- MFA
- Conditional Access
- Zero Trust Principles
- Identity Security

## What I Configured

- Security Groups
- Authentication Methods Review

## What I Inspected

- Conditional Access Overview
- Authentication Methods

## What I Validated

- Conditional Access licensing requirements
- Authentication method administration options

## Licensing Constraints

- Microsoft Entra ID Premium licensing is required for creating and enforcing Conditional Access policies.

# Conditional Access Overview

![Conditional Access Overview](screenshots/conditional-access-overview.PNG)

**Figure 1.** Microsoft Entra Conditional Access Overview. Conditional Access is Microsoft's policy engine for implementing Zero Trust principles by evaluating conditions and enforcing security controls before granting access.

## Security Observation

Conditional Access evaluates access requests based on a combination of conditions and controls.

Examples include:

- User location
- Device state
- Application being accessed
- User or sign-in risk

Controls may include:

- Multi-Factor Authentication (MFA)
- Device Compliance
- Session Restrictions
- Access Blocking

## Learning Outcome

This exercise introduced Conditional Access as a core Zero Trust capability within Microsoft Entra. Conditional Access enables organizations to make dynamic access decisions based on risk, user context, and security requirements.

## Licensing Note

The Conditional Access portal indicates that Microsoft Entra ID Premium licensing is required for creating and enforcing Conditional Access policies. This highlights the dependency between advanced identity security capabilities and Entra licensing tiers.


# Authentication Methods

![Authentication Methods](screenshots/authentication-methods.PNG)

**Figure 2.** Authentication Methods configured within Microsoft Entra ID. Authentication methods determine how users verify their identities and provide the foundation for Multi-Factor Authentication (MFA) enforcement.

## Security Observation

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

## Learning Outcome

This exercise demonstrated how authentication methods are managed at the user level within Microsoft Entra ID. Authentication methods serve as a prerequisite for implementing Zero Trust controls such as Multi-Factor Authentication and Conditional Access.


# Zero Trust Principles

## Zero Trust Access Flow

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

## Verify Explicitly

Every access request should be validated.

Examples:

- User identity
- Location
- Device
- Risk level

## Least Privilege

Users should receive only the permissions necessary to perform their responsibilities.

## Assume Breach

Organizations should operate under the assumption that attackers will eventually gain access to systems.

# Architect Takeaway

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

# Security Reflection

Traditional security trusted users after login.

Zero Trust assumes trust must be continuously evaluated.

Conditional Access is one of Microsoft's primary mechanisms for implementing Zero Trust principles.

# Conclusion

This lab explored Microsoft Entra's identity protection capabilities through Authentication Methods and Conditional Access.

Key takeaways include:

- Authentication methods are foundational to identity security.
- MFA provides an additional layer of defense beyond passwords.
- Conditional Access enables dynamic access decisions based on risk and context.
- Zero Trust assumes that trust must be continuously evaluated rather than implicitly granted.

These concepts form the foundation for advanced identity governance and privileged access controls explored in subsequent labs.