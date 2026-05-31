# Microsoft Entra Emergency Access Accounts

This repository provides a complete reference architecture for implementing Microsoft Entra Emergency Access ("Break Glass") accounts. It covers threat modelling, Microsoft best practices, a recommended implementation incorporating Restricted Management Administrative Units, and operational procedures for monitoring, testing, and incident response. This implementation supports controls aligned with NIST SP 800-63B, ISO 27001 Annex A.9, and CIS Controls 5 and 6.

**Last Updated:** May 2026

---

# Threat Model

Emergency Access Accounts exist to maintain tenant access during security incidents, service outages or administrative failures. 

The following threats are considered:

- Conditional Access misconfiguration
- MFA system failures
- Identity provider outages
- Federation failures
- Privileged Identity Management outages
- Administrative account compromise
- Accidental account deletion
- Accidental account modification
- Malicious insider activity
- Loss of authentication devices
- Tenant-wide lockout scenarios

Each of these threat vectors is mitigated by one or more of the features of properly configured Emergency Access Accounts.

> **Note:** Accidental account deletion and modification are not covered in the standard Microsoft best practice guidance. This implementation addresses these risks through the use of **Restricted Management Administrative Units (RMAUs)**, which prevent unauthorised modification or deletion by any administrator, including other Global Administrators. See the [Restricted Management Administrative Unit](#restricted-management-administrative-unit) section for full details.

---

# Microsoft Best Practices - Entra Emergency Access Accounts

## Purpose

The following section summarises the best practices outlined by Microsoft for Emergency Access accounts. These concepts should serve as the foundation for configuring Emergency Access accounts with the appropriate trade-offs for the target security environment.

---

## Account Design

### Maintain at Least Two Emergency Access Accounts

Maintain a minimum of **two emergency access accounts** to provide redundancy. If one account becomes unavailable, a second account remains accessible.

### Use Cloud-Only Accounts

Emergency access accounts should:

- Use the default `*.onmicrosoft.com` domain.
- Be cloud-only accounts.
- Not be federated.
- Not use custom domains.

This reduces dependency on external identity providers and minimises authentication failure scenarios.

### Permanent Global Administrator Assignment

Assign the **Global Administrator** role permanently to emergency access accounts.

Do **not** use Privileged Identity Management (PIM) for these accounts, as emergency access must remain available even if PIM or related services experience an outage.

### No Individual Ownership

Emergency access accounts must not be associated with a specific employee, administrator, or service owner. Ownership should remain organisational rather than personal.

---

## Authentication and Security

### Phishing-Resistant MFA

Protect emergency access accounts using phishing-resistant authentication methods such as:

- FIDO2 security keys (e.g. YubiKey)
- Certificate-Based Authentication (CBA)

Avoid reliance on weaker authentication mechanisms wherever possible.

### Authentication Independence

Emergency access accounts should use authentication methods that are independent of those used by day-to-day administrator accounts.

This helps ensure access remains available if standard authentication methods become unavailable.

### Secure Administrative Workstations

Emergency access accounts should only be used from highly secure administrative workstations, such as:

- Privileged Access Workstations (PAWs)
- Dedicated administrative devices

---

## Credential Storage

### Secure Physical Storage

Emergency access account credentials and recovery materials should be stored in:

- Secure, fire-resistant safes
- Physically separate locations
- Controlled-access facilities

This protects against both physical loss and site-specific disasters.

---

## Conditional Access

### Exclude from All Conditional Access Policies

Create a dedicated security group for emergency access accounts and exclude this group from **all Conditional Access policies**.

Emergency access accounts should not be directly targeted by Conditional Access controls, ensuring access remains available during policy misconfigurations or service disruptions.

---

## Monitoring and Alerting

### Real-Time Monitoring

Implement monitoring and alerting for:

- Successful sign-in attempts
- Failed sign-in attempts
- Account modifications
- Role assignment changes
- Credential or authentication method changes

Alerts should be generated in real time and sent to the appropriate security and operational teams.

---

## Testing and Validation

### Quarterly Testing

Test all emergency access accounts at least once every **90 days** to verify:

- Successful authentication
- MFA functionality
- Conditional Access exclusions
- Alert generation
- Credential accessibility

Document all test results and remediation actions where required.

---

## Governance and Compliance

### Post-Incident Review

Any use of an emergency access account should trigger a formal review to confirm:

- The use was authorised.
- The emergency access process was followed.
- Actions taken were appropriate.
- Any lessons learned are documented.

---

## Summary Checklist

The following checklist can be used as a reference when planning or auditing an Emergency Access account implementation:

1. Maintain at least two emergency access accounts.
2. Use cloud-only `onmicrosoft.com` accounts.
3. Assign permanent Global Administrator privileges.
4. Ensure accounts are not associated with individuals.
5. Use phishing-resistant MFA (FIDO2 or CBA).
6. Use authentication methods independent from standard admin accounts.
7. Restrict usage to secure administrative workstations.
8. Store credentials securely in separate physical locations.
9. Exclude accounts from all Conditional Access policies.
10. Configure real-time monitoring and alerting.
11. Test accounts at least every 90 days.
12. Conduct a post-incident review after every use.

---

**Reference:**

https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access

---

# Recommended Implementation

This section provides a step-by-step implementation guide that builds on the Microsoft best practices above, incorporating additional protections, most notably the use of Restricted Management Administrative Units.

## Account Configuration

Create two Emergency Access Accounts that are cloud only. It is advised that these names clearly show what the account is for so using some variation of "emergency" or "break-glass" is typical. An example of this would be:

- emergencyadmin01@tenant.onmicrosoft.com
- emergencyadmin02@tenant.onmicrosoft.com

Configure each password to be complex, randomly generated, and set to never expire. Consider excluding visually ambiguous characters (e.g., `I`, `l`, `O`, `0`) to reduce transcription errors during high-pressure scenarios.

## Authentication Configuration

Configure each account with:

### Primary Authentication

- FIDO2 Security Key

### Secondary Authentication

- Backup FIDO2 Security Key
- Time-Based One Time Password (TOTP)

A secure shared TOTP solution accessible to all authorised emergency access users is recommended (e.g., Bitwarden or equivalent enterprise password manager with TOTP support).

## Emergency Access Security Group

For environments with only two emergency access accounts, individual account exclusion from Conditional Access and other policies achieve the same goal. For organisations managing more than two accounts, or where the number of accounts may increase over time, a dedicated security group is recommended from the outset to simplify ongoing policy management.

## Restricted Management Administrative Unit

**This is an extended protection beyond the standard Microsoft baseline.** Restricted Management Administrative Units (RMAU) prevent any administrator, including other Global Administrators, from modifying or deleting emergency access accounts without explicit scope. This mitigates risks of accidental deletion, accidental modification, and insider threats that are not addressed by the default Microsoft guidance.

```
AU-EmergencyAccess
```

Place all emergency access accounts inside the administrative unit and configure all emergency access accounts and the solution owner as a user administrator of this AU. (Solution owner is the person responsible for creating and maintaining the emergency access accounts.)

This prevents any administrator other than the User Administrators scoped to this AU from modifying or deleting these accounts, including other Global Administrators.

> **Note:** Global Administrators and Privileged Role Administrators retain the ability to add themselves to this RMAU, but doing so requires additional deliberate effort and can be monitored and alerted upon.

## Monitoring and Alerting

Emergency access account activity should be integrated into the existing alerting infrastructure where possible. Alerts should be generated in real time, and recipients should be notified through high-priority channels.

My recommended approach is to use an Azure Log Analytics workspace. To configure this from scratch, complete the following steps:

- Create or use an existing Azure subscription.
- Create a resource group.
- Create a Log Analytics workspace.
- In Microsoft Entra, configure diagnostic settings to send sign-in logs and audit logs to this workspace.
- Create an action group with contact details for users who need to be alerted (Email, SMS, Push, or Voice).
- Create alert rules using KQL for each log type to monitor (sign-ins, account modifications, role changes, etc.).

This is a high-level overview of the required infrastructure. Refer to Microsoft's documentation and KQL reference resources for detailed configuration guidance.

## Conditional Access Policy Exclusion

Review each Conditional Access policy and add both emergency access accounts (or the dedicated security group) under excluded users. During the testing phase, confirm via the sign-in logs that no Conditional Access policies were applied to these accounts.

If Conditional Access policies are managed as Policy as Code (PaC), these exclusions can be applied programmatically within the relevant repository.

## Global Administrator Role Assignment

Once all other configuration steps are complete and the accounts are ready for use, assign the Global Administrator role via the Roles section in Microsoft Entra. Ensure the assignment is made without creating or adding to a scope.

## Testing and Validation

Test every variation of sign-in and modification that could or should trigger an alert. This step is critical and should not be missed. It is where configuration gaps are most likely to be identified.

Conduct a supervised dry run with each authorised user to ensure familiarity with the emergency access process. Ensure they have access to the runbook listed below.

## Documentation

- Create internal documentation covering the full configuration of the emergency access accounts, including authentication methods, RMAU setup, monitoring rules, and Conditional Access exclusions.
- Store this documentation securely and apply the appropriate level of document classification and protection.
- Create a runbook for emergency access users detailing the step-by-step process for using these accounts.

---

# Risk Reduction and Security Benefits

The implementation described in this repository helps mitigate several common risks.

| Risk | Mitigation |
|--------|------------|
| Conditional Access lockout | Emergency accounts excluded from all Conditional Access policies |
| MFA outage | Independent authentication methods available |
| Federation failure | Cloud-only accounts using onmicrosoft.com domain |
| PIM outage | Permanent Global Administrator assignment |
| Security key loss | Secondary authentication method available |
| Credential compromise | Phishing-resistant MFA and monitoring |
| Accidental account deletion | Restricted Management Administrative Unit |
| Accidental account modification | Restricted Management Administrative Unit |
| Administrative account compromise | Restricted Management Administrative Unit |
| Insider threat | Alerting, auditing, and Restricted Management Administrative Unit |

# Compliance Alignment

This implementation supports controls aligned with the following industry frameworks:

| Framework | Relevant Controls |
|-----------|-------------------|
| **NIST SP 800-63B** | Authentication assurance levels and phishing-resistant authenticators |
| **ISO 27001** | Annex A.9 — Access Control |
| **CIS Controls v8** | Control 5 (Account Management), Control 6 (Access Control Management) |
| **SOC 2** | CC6.1 — Logical and Physical Access Controls |

---

<div align="center">

**Built by Nathan Shepherd** · [LinkedIn](https://uk.linkedin.com/in/nathan-marcus-shepherd) · [Portfolio Hub](https://github.com/nmshepherd)

</div>
