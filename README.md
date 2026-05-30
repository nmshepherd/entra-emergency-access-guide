# emergency-access-accounts
Microsoft Entra Emergency Access (Break Glass) account design, governance, monitoring, and operational documentation.

Microsoft Entra Emergency Access Account Best Practices
Purpose

# Microsoft Entra Emergency Access Account Best Practices

## Purpose

Emergency access accounts (also known as "break glass" accounts) provide administrative access to Microsoft Entra ID during scenarios where standard administrative accounts are unavailable. These accounts should only be used during genuine emergency situations and must be protected with additional controls.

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

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#create-emergency-access-accounts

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

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#create-emergency-access-accounts

### Authentication Independence

Emergency access accounts should use authentication methods that are independent of those used by day-to-day administrator accounts.

This helps ensure access remains available if standard authentication methods become unavailable.

### Secure Administrative Workstations

Emergency access accounts should only be used from highly secure administrative workstations, such as:

- Privileged Access Workstations (PAWs)
- Dedicated administrative devices

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#configuration-requirements

---

## Credential Storage

### Secure Physical Storage

Emergency access account credentials and recovery materials should be stored in:

- Secure, fire-resistant safes
- Physically separate locations
- Controlled-access facilities

This protects against both physical loss and site-specific disasters.

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#store-account-credentials-safely

---

## Conditional Access

### Exclude from All Conditional Access Policies

Create a dedicated security group for emergency access accounts and exclude this group from **all Conditional Access policies**.

Emergency access accounts should not be directly targeted by Conditional Access controls, ensuring access remains available during policy misconfigurations or service disruptions.

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#conditional-access-considerations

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

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#monitor-sign-in-and-audit-logs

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

**Reference:**  
https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access#auditability-and-compliance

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
