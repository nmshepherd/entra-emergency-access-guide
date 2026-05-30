# Microsoft Entra Emergency Access Accounts

## Overview

This repository provides guidance, configuration recommendations, and operational procedures for implementing Microsoft Entra Emergency Access Accounts (commonly known as "Break Glass" accounts).

The goal of this repository is to provide a secure, resilient, and auditable implementation aligned with Microsoft recommendations while incorporating additional operational safeguards.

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

Each of these is threat vectors are mitigated by one or more of the features of properly configured Emergency Access Accounts. **Not covered in Microsoft best practice is the accidental account deletion/modification which I have added and is being controlled by Restricted Management Administrative Units. Check that section out for more detail!**

---

# Microsoft Best Pracices - Entra Emergency Access Accounts

## Purpose

These are the best practices outlined by Microsoft for Emergency Access accounts. You should be familiar with these concepts and use them as a starting point to configure your Emergency Access accounts with the desired trade offs that suit your security practice. 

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

- [ ] Maintain at least two emergency access accounts.
- [ ] Use cloud-only `onmicrosoft.com` accounts.
- [ ] Assign permanent Global Administrator privileges.
- [ ] Ensure accounts are not associated with individuals.
- [ ] Use phishing-resistant MFA (FIDO2 or CBA).
- [ ] Use authentication methods independent from standard admin accounts.
- [ ] Restrict usage to secure administrative workstations.
- [ ] Store credentials securely in separate physical locations.
- [ ] Exclude accounts from all Conditional Access policies.
- [ ] Configure real-time monitoring and alerting.
- [ ] Test accounts at least every 90 days.
- [ ] Conduct a post-incident review after every use.

---

**Reference:**

https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access

---

# Recommended Implementation


## Account Configuration

Create two Emergency Access Accounts that are cloud only:

- emergencyadmin01@tenant.onmicrosoft.com
- emergencyadmin02@tenant.onmicrosoft.com

Configure the password to be complex, randomly generated and not expire. I'd also advise removing any character that could be questionable if required to type such as I, l, O or 0. 

## Authentication Configuration

Configure each account with:

### Primary Authentication

- FIDO2 Security Key

### Secondary Authentication

- Backup FIDO2 Security Key
- Time-Based One Time Password (TOTP)

For the TOTP, I'd recommend a service that offers a secure shared TOTP solution that is accessible to all users who have access to the emergency access accounts such as Bitwarden. 

## Emergency Access Security Group

If you're using just two emergency access accounts like most non-global enterprises, personally I'd skip this step. Excluding two seperate accounts from conditional access and other policies is effectively the same amount of effort and excluding one group. If you've got more than two accounts or might expand to more, you should set this up now.

## Restricted Management Administrative Unit

Create a dedicated administrative unit and select the restricted management on the creation page. (This requires P1 license for each administrator)

```
AU-EmergencyAccess
```

Place all emergency access accounts inside the administraive unit and configure all emergency access account and the solution owner as a user administrator of this AU. (Solution owner is the person responsible for creating and maintaining the emergency access accounts.)

This will stop any admin other that the user administrators with this AU scope from modifying/deleting these accounts including other global administrators. (Other global administrators and privilege role administrators will be able to add themselves to this AU if they want but requires additional effort and you can alert on that.)

## Monitoring and Alerting

You should configure this into your current alerting procedure where possible. These alerts should be in real time and the recipients of these alerts should be notified in no uncertain terms.

I'd recommend using a log analystics workspace to configure these alerts. To do this from scratch you'll need to complete these steps.

- Create or use an Azure subscription
- Create a resource group
- Create a log analytics workspace
- In Entra, configure diagnostics setting to send sign-in logs and audit logs to this workspace.
- Create an action group with contact details of users who need to be alerted (Email/SMS/Push/Voice)
- Create an alert using KQL for each type log you wish to alert on. (sign-ins, account modifications, role changes etc)

This is a high level overview of what is needed. I'd recommend Microsoft's documentation and other KQL support resources to properly configure these alerts.

## Conditional Access Policy Exclusion

Go through each of your conditional access polices and add both users (or group) under excluded users. When you test later, confirm in Sign-in logs that no conditional access policies applied.

If you're using conditional access policies-as-code, you can do this programically in your given repository. 

## Global administrator Role Assignment

Once you've completed all other steps and these accounts are ready to go, assign them Global Administrator via the roles section in Entra. Ensure you don't create or add to a scope.

## Testing and Validation

Test out every variation of sign-in and moditfication that could or should trigger an alert. This is the stage where you'll catch anything missed so don't skip it! This will likely trigger multiple alerts so ensure every user who gets notified is aware beforehand. Review and iterate until satified. 

## Documentation

Create documentation on how you've configured these alerts, store it somewhere secure and mark it with the appropriate level of document protection. 

You'll also want to create a runbook and provide it to your Emergency Access users so they are familiar with how to use them. Nothing is better than a dry run to really cement the understanding so I'd encourage you to allow each user who has access to these accounts to go through a test run. 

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

