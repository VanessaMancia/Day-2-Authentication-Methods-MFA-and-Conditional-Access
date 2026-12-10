# Day 2 — Implement Authentication and Access Management (Microsoft Entra ID)

Hands-on authentication and access-control labs in my own Microsoft Entra ID test tenant, built while preparing for the **Microsoft SC-300: Identity and Access Administrator** exam.

> **Lab environment:** personal, non-production Entra ID tenant used only for training.
> No work, client, or production systems were involved. Tenant IDs, object IDs, request IDs, and full usernames are redacted in all screenshots. No MFA codes, QR codes, or passwords appear anywhere.

---

## Skills demonstrated

| Area | What I did |
|---|---|
| Authentication methods | Reviewed the Microsoft Authenticator policy, targeting, and number matching without changing tenant settings |
| MFA | Completed and verified a fresh MFA challenge for a test user |
| Conditional Access | Built a narrowly scoped MFA policy in **Report-only** mode, with admin and emergency-access exclusions |
| Policy testing | Used the **What If** tool to prove who a policy does and doesn't apply to, and caught a scoping mistake before it caused a gap |
| Troubleshooting | Read sign-in logs to tell a fresh MFA prompt apart from a reused session token, and to interpret report-only results |
| Least privilege | Granted each admin role only for the lab that needed it, then removed it |

## Environment

| Item | Value |
|---|---|
| Tenant | Personal Entra ID test tenant (`<tenant>.onmicrosoft.com`) |
| Licensing | Microsoft Entra ID P2 (trial), assigned only to the test user |
| Baseline protection | **Security Defaults enabled** (left on throughout) |
| Configuring admin | `SC300-Lab-Admin` — Privileged Role Administrator; temporary lab roles added and removed per lab |
| Test user | `SC300-Lab-Helpdesk` — P2 licensed, Microsoft Authenticator registered |
| Emergency access | Separate cloud-only Global Administrator, excluded from all policies |

---

## Lab 1 — Authentication methods and MFA

### Objective
Review how Microsoft Authenticator is configured in the tenant, then prove a test user completed a **fresh** MFA challenge using sign-in logs.

### Why it matters
"MFA is enabled" isn't the same as "MFA happened." Admins have to tell apart a method being **allowed**, a user having **registered** it, and a user actually **completing** a challenge, because audits and incident investigations depend on that difference.

### What I configured
1. Temporarily gave the configuring admin **Global Reader**, a read-only role, so it could view the methods policy and sign-in logs without being able to change them. A separate Global Administrator made the assignment, so the configuring admin never raised its own privileges.
2. Reviewed the **Microsoft Authenticator** policy: enabled state, who it targets, and authentication mode. No changes saved.
3. Reviewed notification settings, including **number matching**. No changes saved.
4. Checked the **User registration details** report for the test user.
5. Confirmed from the test user's own **Security info** page that Microsoft Authenticator is registered.
6. Signed in as the test user in a clean browser and approved the Authenticator prompt with number matching.
7. Found that sign-in in the logs and checked its **Authentication Details**.
8. Kept Global Reader for the Lab 3 log review and removed it at the end of Day 2.

### Validation
| Check | Result |
|---|---|
| Authenticator policy reviewed, nothing saved | Pass |
| Test user's registered Authenticator method confirmed in Security info | Pass |
| Sign-in log: Status Success, requirement = Multifactor authentication | Pass |
| Authentication Details: Mobile app notification, Succeeded = true (fresh, not "previously satisfied") | Pass — found on the Interrupted event (see note) |
| Temporary Global Reader role removed (end of Day 2) | `<pass/fail>` |

> **Notes:**
> - **Authenticator showed *Disabled*** in the Authentication methods policy, yet the test user could register and use it. Entra also honors the older legacy MFA/SSPR method settings, and **Security Defaults** required MFA. A method that looks disabled in one policy isn't proof that users can't use it.
> - **The registration report returned *No results*** for the test user, while the user's Security info showed Authenticator registered. Reports can lag, so I confirmed at the source.
> - **At first, every Success event showed only** *Previously satisfied / MFA requirement satisfied by claim in the token*. Days later, the matching **Interrupted** events had been processed. Interrupted here meant the "Stay signed in?" prompt, not a failure. Their Authentication Details show **Password** and **Mobile app notification → MFA completed**. The fresh MFA was recorded on the Interrupted step, and the Success event seconds later reused the resulting token.

### Evidence
<img width="767" height="206" alt="image" src="https://github.com/user-attachments/assets/ba63d043-66a4-4a15-adbd-1a02a33c0bdb" />

*Figure 1.1 — Global Reader (read-only) temporarily assigned to SC300-Lab-Admin by a separate Global Administrator.*

<img width="844" height="206" alt="image" src="https://github.com/user-attachments/assets/82348f76-5744-4885-8a04-f4181a8cfe98" />

*Figure 1.2 — Microsoft Authenticator policy reviewed read-only: the modern methods policy shows it disabled, with target All users, registration Optional, and mode Any. No changes saved.*

<img width="463" height="594" alt="image" src="https://github.com/user-attachments/assets/69fd99ac-a953-45fb-ae02-2709129ee93b" />

*Figure 1.3 — Authenticator Configure tab, reviewed read-only: number matching Enabled for all users, OTP off, and app name, location, and companion app settings Microsoft managed. No changes saved.*

<img width="653" height="200" alt="image" src="https://github.com/user-attachments/assets/0b139037-9a36-4333-a458-3cb14b3c5564" />

*Figure 1.4 — Test user's Security info page showing Microsoft Authenticator registered for MFA.*

<img width="1568" height="311" alt="image" src="https://github.com/user-attachments/assets/5ea4a4cc-551c-4e79-a693-e4ac6684a56c" />

*Figure 1.5 — Authentication Details for the test user's sign-in: Password (correct) and Mobile app notification (MFA completed), recorded on the Interrupted "Stay signed in?" step, which proves a fresh second factor.*

### In production I would
- Move users toward **phishing-resistant** methods (passkeys / FIDO2, Windows Hello for Business) and phase out SMS and voice.
- Keep **number matching** and app/location context on for push notifications to reduce MFA-fatigue attacks.
- Use a **registration campaign** and the registration report to find users who haven't set up MFA.
- Use **authentication strengths** in Conditional Access to require stronger methods for admins.
- Complete the **authentication methods migration** so one policy is the single source of truth.

### Key takeaway
MFA has three separate layers: a method can be **allowed** by the tenant, **registered** by the user, and **completed** during a sign-in, and each needs its own proof. In my tenant, Authenticator showed *Disabled* in the Authentication methods policy, but users could still use it through legacy settings and Security Defaults. The registration report showed *No results*, but the user's Security info confirmed Authenticator was registered. The sign-in log proved the user really completed MFA, but on the *Interrupted* ("Stay signed in?") event, not on the *Success* event, which only showed *Previously satisfied* because it reused the new token. The lesson: don't trust a single setting, report, or log row. Check the policy, the user's registration, and every event in the sign-in, and document what the evidence actually shows.

**Control mapping:** NIST 800-53 IA-2 (Identification and Authentication), IA-2(1) (MFA to Privileged Accounts), IA-5 (Authenticator Management)

---

## Lab 2 — Conditional Access: one-user, report-only MFA policy

### Objective
Create a Conditional Access policy that **would** require MFA for one test user, run it in **Report-only** mode, and prove its scope with the What If tool and real sign-in logs.

### Why it matters
A badly scoped Conditional Access policy can lock out every admin in a tenant. Report-only mode lets you see who a policy *would* affect before you turn it on, which is the safe way to roll out access controls.

### What I configured
1. Temporarily gave the configuring admin **Conditional Access Administrator**.
2. Created policy **`SC300-Lab-CA-MFA`**:
   - **Include:** only `SC300-Lab-Helpdesk` (never All users)
   - **Exclude:** the **Global Administrator** role and the configuring admin account, to keep recovery access
   - **Target resources:** All resources
   - **Grant:** Require multifactor authentication (one control only)
   - **State:** **Report-only**
3. Used **What If** for the test user. It first showed the policy would *not* apply; I found and fixed a scoping mistake (see note), and it then *applied*.
4. Used **What If** for the configuring admin: the policy *does not apply* (excluded).
5. Signed in as the test user and checked the **Report-only** tab in the sign-in logs.
6. Removed the temporary role.

### Validation
| Check | Result |
|---|---|
| Exactly one included user; admin and Global Admin role excluded | Pass (after correcting the exclusion) |
| One grant control (Require MFA); policy state Report-only | Pass |
| What If (test user): SC300-Lab-CA-MFA listed under policies that will apply | Pass |
| What If (configuring admin): listed under will **not** apply, reason Users and groups | Pass |
| Sign-in log Report-only result: *User action required* (first factor) / *Success* (after MFA) | Partial — both the Interrupted and Success events reported *Success* (see note) |
| Policy never switched to On | Pass |
| Temporary Conditional Access Administrator role removed | Pass |

> **Notes:**
> - **Security Defaults:** the portal warned that Security Defaults must be disabled before *enabling* a Conditional Access policy, but it allowed saving the policy in Report-only mode. Security Defaults stayed on.
> - **Scoping mistake caught by What If:** What If first reported the policy would not apply to the test user (reason: Users and groups). The cause was a group exclusion (`SC300-Lab-Access`) that contained the test user, and exclusions override inclusions. I replaced it with the intended user exclusion, and What If then showed the policy applying.
> - **No *User action required* result:** in this tenant, the Interrupted event was the "Stay signed in?" prompt, which comes *after* MFA. By then, MFA was already satisfied, so the policy reported *Success* on both events.

### Evidence
<img width="484" height="412" alt="image" src="https://github.com/user-attachments/assets/dce319c8-d41d-45ff-b653-3aa4b541e364" />

*Figure 2.1 — Policy assignments: one test user included; the Global Administrator role and the configuring admin excluded to preserve recovery access.*

<img width="854" height="616" alt="image" src="https://github.com/user-attachments/assets/c5320143-d70b-428c-a9e6-5edfe35deeeb" />

*Figure 2.2 — Grant control set to Require multifactor authentication only; no other controls selected.*

<img width="863" height="336" alt="image" src="https://github.com/user-attachments/assets/81998786-61e8-4802-aa72-ec0baf43936a" />

*Figure 2.3 — SC300-Lab-CA-MFA created as a user policy in Report-only state, saved even with Security Defaults still enabled, so it records results without enforcing them.*

<img width="575" height="140" alt="image" src="https://github.com/user-attachments/assets/3edaf149-374c-4b3c-b4b6-315191fde90f" />

*Figure 2.4 — What If for the test user (Azure Portal, Windows, Browser): SC300-Lab-CA-MFA will apply, Require MFA, Report-only.*

<img width="554" height="144" alt="image" src="https://github.com/user-attachments/assets/81392f05-a031-448b-a9c7-0681bdeee49d" />

*Figure 2.5 — What If for the configuring admin: SC300-Lab-CA-MFA will not apply, reason Users and groups (excluded).*

<img width="1568" height="392" alt="image" src="https://github.com/user-attachments/assets/edb71f07-776e-4e9a-b574-5fb37cd241e1" />

*Figure 2.6 — A real test-user sign-in evaluated by SC300-Lab-CA-MFA in report-only mode. Result: Report-only: Success, because MFA was already satisfied. Nothing was enforced.*

### In production I would
- Roll out every new policy in **Report-only** first, review impact with the Conditional Access insights workbook, then enable it in stages.
- Keep **two emergency access (break-glass) accounts** excluded from all policies and monitor every sign-in to them.
- Target **groups**, not individual users, so policy scope follows group membership, and audit exclusion groups regularly so they don't quietly exclude people.
- Plan the move from **Security Defaults to Conditional Access** deliberately: build matching baseline policies in Report-only, then switch over.
- Build a baseline set: MFA for all users, stronger MFA for admins, block legacy authentication, and risk-based policies with P2.

### Key takeaway
Report-only lets you see exactly what a Conditional Access policy *would* do on real sign-ins without enforcing anything, so you can test before turning it on. Exclusions protect recovery access, because the excluded Global Admins and the configuring admin can't be locked out. Exclusions also override inclusions, so excluding a group quietly excludes everyone in it. I caught that with What If before it could cause a real gap, which shows why every policy should be tested before it's enforced.

**Control mapping:** NIST 800-53 AC-3 (Access Enforcement), IA-2(1) (MFA), CM-3 (Configuration Change Control — test before enforcing), AC-2 (emergency access)

---

## Lab 3 — Authentication troubleshooting with sign-in logs

### Objective
Use my own Day 2 sign-ins to read the sign-in logs like an investigator: status, authentication details, and Conditional Access report-only results.

### Why it matters
When a user says "I can't sign in" or an auditor asks "prove MFA is working," the sign-in log is the evidence. Knowing what each field means helps you fix the real cause instead of resetting passwords or adding admin roles that don't help.

### What I did
1. Filtered **Sign-in logs** to the test user over the last 7 days. Each test sign-in appeared as a pair: an **Interrupted** event, then a **Success** event seconds later.
2. Opened an **Interrupted** event's **Basic info**: it was the "Stay signed in?" prompt, an expected step that comes after MFA, not a failure.
3. Opened its **Authentication Details**: **Password** (correct) and **Mobile app notification → MFA completed**, which is the fresh second factor.
4. Compared it with the **Success** event that followed, which showed only *Previously satisfied / MFA requirement satisfied by claim in the token*, because it reused the token from the step before.
5. Opened **Report-only** on both events: SC300-Lab-CA-MFA reported *Success* on each, because MFA had already been completed.
6. 6. Investigated a real **Failure** event: error **50126** (invalid username or password) at the first-factor step, followed seconds later by a successful sign-in with MFA, which points to a typo. In production, a single 50126 needs no action, repeated ones for one user point to a forgotten password or lockout, and many across users from unfamiliar IPs suggest password spray.
7. Reviewed (from the course's reference example, not my own tenant) that error **50105** means the app requires user assignment. The fix is to assign the user to the app, not to reset a password or disable MFA.

### Validation
| Check | Result |
|---|---|
| Found my test sign-ins by user and time | Pass |
| Told apart a fresh MFA challenge from a previously satisfied token claim | Pass |
| Read Report-only results on the Interrupted and Success events, and can explain why both showed *Success* | Pass |
| Diagnosed a real Failure event from its error code | `<pass/fail>` |
| Can explain error 50105 and the correct fix | Pass |

### Evidence
<img width="851" height="503" alt="image" src="https://github.com/user-attachments/assets/82dd87f0-9167-42aa-9cee-8344b088cd35" />

*Figure 3.1 — Sign-in logs filtered to the test user over the last 7 days. The Day 2 sign-ins include Interrupted events, successes, and one failure.*

<img width="1265" height="952" alt="image" src="https://github.com/user-attachments/assets/696791da-7bf3-4742-b90f-553da1fed336" />

*Figure 3.2 — An Interrupted event for the test user: the "Stay signed in?" prompt, an expected step in the sign-in flow that comes after MFA, not a failure.*

<img width="1568" height="380" alt="image" src="https://github.com/user-attachments/assets/7bf5daa3-25c4-4ae2-9ed5-54b7f6bb0df7" />

*Figure 3.3 — Authentication Details for the Interrupted event: Password (correct) and Mobile app notification (MFA completed), proving a fresh second factor under Security Defaults.*

<img width="1568" height="393" alt="image" src="https://github.com/user-attachments/assets/78a062ae-2e8d-4429-83a2-4fbb4a364c5a" />

*Figure 3.4 — The Success event 11 seconds later (same sign-in): Previously satisfied / MFA requirement satisfied by claim in the token. It reused the token from the Interrupted step rather than showing a new prompt.*

<img width="856" height="434" alt="image" src="https://github.com/user-attachments/assets/d7e1d080-acbd-4a60-907d-3e837ddbb9f7" />

*Figure 3.5 — Failure event: error 50126 (invalid username or password) at the first-factor step. A correct retry seconds later succeeded with MFA, which indicates a simple typo rather than an attack.*

### In production I would
- Send sign-in and audit logs to a **Log Analytics workspace or SIEM** (e.g., Microsoft Sentinel) for longer retention and alerting.
- Build saved queries for common helpdesk cases: account locked, MFA failed, app assignment missing, CA blocked.
- Give helpdesk staff **Reports Reader** for log access instead of a broader admin role.
- Read **every event in a sign-in sequence**, not just the final Success, and allow time for delayed events before drawing conclusions.

### Key takeaway
One sign-in can create several log events, and the important evidence isn't always on the *Success* row. In my tenant, the fresh MFA (Password + Mobile app notification) was recorded on the **Interrupted** "Stay signed in?" event, while the *Success* event seconds later only showed *Previously satisfied* because it reused that token. Some events also showed up days later than others. When investigating, filter by user and time, open every event in the sequence, check Authentication Details and Report-only, and wait for delayed events before concluding something didn't happen.

**Control mapping:** NIST 800-53 AU-6 (Audit Record Review, Analysis, and Reporting), AU-2 (Event Logging), IR-4 (Incident Handling)

---

## Temporary role log (least privilege)

| Lab | Role granted to configuring admin | Removed after lab |
|---|---|---|
| Lab 1 | Global Reader (read-only) | Kept for Lab 3 |
| Lab 2 | Conditional Access Administrator | Yes |
| Lab 3 | Global Reader (same assignment as Lab 1) | `<yes/no>` |

A read-only role was chosen for the inspection-only labs instead of a write role such as Authentication Policy Administrator.

## Security and privacy notes
- No passwords, MFA codes, QR codes, or recovery information appear in this repository.
- Tenant IDs, object IDs, request IDs, IP addresses, and full UPNs are redacted in screenshots.
- The Conditional Access policy was kept in Report-only mode and never enforced.
- Security Defaults stayed enabled for the whole lab; no tenant-wide security settings were changed.
- Step-by-step instructions came from a paid course and are summarized in my own words, not reproduced.

## References
- [SC-300 exam study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/sc-300)
- [Manage authentication methods](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods-manage)
- [Security defaults in Microsoft Entra ID](https://learn.microsoft.com/entra/fundamentals/security-defaults)
- [Conditional Access report-only mode](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Conditional Access What If tool](https://learn.microsoft.com/entra/identity/conditional-access/what-if-tool)
- [Emergency access accounts](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
- [Sign-in logs in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-ins)
