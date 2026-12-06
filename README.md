# Emergency access accounts in Microsoft Entra ID

*Design guide: how I'd set up emergency access accounts in Microsoft Entra ID, based on building them in production.*

If Conditional Access, MFA or federation breaks, emergency access accounts are how you get back into the tenant. This guide adds my recommendations to Microsoft's baseline, including one it doesn't cover, putting the accounts in a restricted management administrative unit so no other admin can change or delete them.

## How it fits together

```mermaid
flowchart TB
    CA["<b>Conditional Access</b><br/>Excluded from<br/>every policy"]
    subgraph RMAU["Restricted management administrative unit"]
        direction LR
        A1["<b>emergencyadmin01</b><br/>Global Administrator<br/>Permanent assignment<br/>Passkey or certificate"]
        A2["<b>emergencyadmin02</b><br/>Global Administrator<br/>Permanent assignment<br/>Passkey or certificate"]
    end
    subgraph ALERT["Alerting"]
        direction LR
        LOGS["<b>Entra ID logs</b><br/>Sign-in and audit logs"] --> LA["<b>Log Analytics workspace</b>"]
        LA --> AR["<b>Alert rules</b><br/>Sign-ins, roles,<br/>auth methods, RMAU role"]
        AR --> AG["<b>Action group</b><br/>Email, SMS,<br/>voice or app push"]
    end
    CA -. excludes .- RMAU
    RMAU -- activity --> ALERT
```

## My recommendations

My recommendations build on the [Microsoft baseline](#microsoft-baseline) further down. Where Microsoft says what to do, I add how I'd do it and the pitfalls to watch for.

### 1. Give the accounts clear names

I'd keep the baseline's two cloud-only accounts on the `onmicrosoft.com` domain and give them clear names, such as `emergencyadmin01`, `breakglass01` or `tenantrecovery01`.

The trade-off is that an obvious name tells an attacker which account to aim at. But anyone who can read the directory can list who holds Global Administrator, so an obscure name hides nothing. So a clear name costs nothing in security, and it saves time in an incident, when people need the right account fast. Every sign-in raises an alert either way (see the alerting recommendation below).

### 2. Phishing-resistant authentication, and care over any backup

I'd register two FIDO2 security keys per account, stored apart, or use certificate-based authentication. Microsoft now [enforces MFA](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication) on the Azure portal, the Entra admin centre and Azure management tools, and that includes emergency accounts, so a password alone won't get you in. Keep each key apart from its PIN, and use the keys only for a test or a real emergency.

If you decide you also need a separate backup method, such as a TOTP code kept in a password manager, you can add one, but it opens a potential route into these accounts for bad actors. Think carefully about how you'd secure that secret, and put physical, technical and procedural barriers around it.

**Important:** if you decide to use a password manager, make sure signing in to it doesn't federate through Entra ID. If it does, a lockout takes the password manager down with it, and you lose the backup when you need it.

### 3. Protect the accounts with a restricted management administrative unit

I'd place both accounts in a [restricted management administrative unit](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/admin-units-restricted-management) (RMAU). Tenant-wide admins, including other Global Administrators, then can't reset the password, change the authentication methods or delete the account. That gives two protections. First, a compromised admin account can't take over an emergency account to step up to Global Administrator; for example, a Privileged Authentication Administrator can no longer reset its methods and sign in as it. Second, and probably more important, it guards against day-to-day mistakes, such as a bulk script or clean-up task that changes or deletes the account by accident.

The trade-off is that a Global Administrator or Privileged Role Administrator can still assign themselves a role scoped to the RMAU, however, that matters little. Anyone holding either role is already a Global Administrator or can make themselves one, so taking over an emergency account gains them nothing.

### 4. Exclude the accounts from every Conditional Access policy

I'd exclude both accounts, directly or through a dedicated group, from every policy as a rule. With only two accounts, direct exclusion is simpler; however, some other settings only accept groups, such as the exclusions in the Authentication methods policy. Either way is fine.

If you can, manage Conditional Access as code, or use [Conditional Access policy plans](https://learn.microsoft.com/en-us/entra/identity/conditional-access/how-to-create-conditional-access-policy-plan) (in preview at the time of writing). Either way, you set the exclusion once and it applies to every policy: as code, through the shared template; in a plan, through its shared conditions, which no single rule can override.

### 5. Alert on every sign-in, and send alerts somewhere that still works in an outage

I'd send Entra sign-in and audit logs to a Log Analytics workspace and alert on any sign-in, successful or failed, as well as on role, authentication method and RMAU changes. Any use of these accounts should be a surprise to nobody.

Send the alerts through an Azure Monitor action group. Email alone isn't enough when the mailboxes sign in through the same tenant, so add channels that still reach people when Entra ID is down: SMS, voice calls or Azure mobile app push notifications. On top of those, you can email a Teams channel for visibility (Teams signs in through Entra ID too, so it can't be the only channel), or use a webhook to raise an incident in a third-party incident response platform, if you have one.

### 6. Assign Global Administrator permanently, and last

The accounts hold Global Administrator as a permanent assignment, not through PIM, so they still work if PIM is unavailable. Assign the role as the very last step, after authentication, RMAU, exclusions, alerting and final testing have been completed. Therefore, the account is never privileged without its protection.

### 7. Test the accounts and the runbook regularly

Write a runbook for using the accounts, then run a supervised dry run with each person authorised to use the accounts. Tell everyone who receives the alerts beforehand, so the test isn't mistaken for an incident. Use the test to check the runbook works, and fix it if it doesn't. In a real emergency, the last thing you need is a runbook nobody can follow.

I won't prescribe how often to test, as that's your call, but don't skip it. Testing is where the gaps show up. In my experience, it's the step most likely to be skipped once the accounts are live.

## Microsoft baseline

The baseline comes from Microsoft's guidance, [Manage emergency access admin accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access), which covers these points:

- At least two cloud-only accounts on the `onmicrosoft.com` domain, not tied to a person
- Global Administrator assigned permanently, not through PIM
- Phishing-resistant authentication (passkey or certificate-based), independent of everyday admin methods
- Credentials stored securely, in separate locations
- Excluded from Conditional Access policies that could block access
- Monitoring and alerting on every sign-in and change
- Regular testing, at least every 90 days
- A review after every use

---

Last updated December 2026.
