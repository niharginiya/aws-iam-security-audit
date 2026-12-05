# 🔐 AWS IAM Security Audit

**Auditing an AWS account's IAM setup, finding security risks, and fixing them**

![AWS](https://img.shields.io/badge/AWS-IAM-orange?logo=amazoniam&logoColor=white)
![Tool](https://img.shields.io/badge/Tool-Access%20Analyzer-blueviolet)
![Tool](https://img.shields.io/badge/Tool-Credential%20Report-blue)
![Tool](https://img.shields.io/badge/Tool-Policy%20Simulator-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 👤 Intern Details

| Field | Details |
|---|---|
| **Intern ID** | CIS266 |
| **Full Name** | Nihar Giniya |
| **No. of Weeks** | 4 (02 December 2026 to 30 December 2026) |
| **Project Name** | AWS IAM Security Audit |
| **Project Scope** | Audit the IAM configuration of an AWS account using the credential report, the IAM Policy Simulator and IAM Access Analyzer. Identify excessive permissions, missing MFA, unused credentials and weak password rules, apply fixes, and verify the result. |
| **Internship** | Cloud Computing Internship, CodTech IT Solutions |

**Audit date:** 05 December 2026

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Tools Used](#-tools-used)
4. [Project Structure](#-project-structure)
5. [Audit Summary](#-audit-summary)
6. [Audit Steps and Evidence](#-audit-steps-and-evidence)
7. [Detailed Findings and Remediation](#-detailed-findings-and-remediation)
8. [Before and After](#-before-and-after)
9. [Recommendations](#-recommendations)
10. [Security of This Repository](#-security-of-this-repository)
11. [Key Learnings](#-key-learnings)
12. [Conclusion](#-conclusion)

---

## 📖 Project Overview

Identity and Access Management (IAM) decides who can do what in an AWS account, so a weak IAM setup is one of the most common causes of cloud security incidents. This project reviews an account's IAM users, permissions and account settings, records what is wrong, fixes it, and checks that the fix worked.

A test user, `audit-test-user`, was created with deliberately risky settings (full administrator access, no MFA, an unused access key). These were then found with AWS audit tools and remediated.

## 🎯 Objectives

- List all IAM users and check their MFA, activity and credential age.
- Detect over-privileged access (full administrator rights).
- Find unused or unnecessary credentials such as access keys.
- Review the account password policy.
- Check the root account and external access findings.
- Fix each issue and verify the result with evidence.

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| IAM console (users, groups, policies) | Review identities and permissions |
| IAM **Credential report** | Account-wide credential status (MFA, keys, passwords) |
| **PowerShell** | Filter the credential report ([commands](documentation/audit-commands.md)) |
| IAM **Policy Simulator** | Prove what a user can and cannot do |
| IAM **Access Analyzer** (external access) | Detect resources shared outside the account |

## 📂 Project Structure

```
aws-iam-security-audit/
├── README.md
├── documentation/
│   └── audit-commands.md
└── screenshots/
    ├── 01-iam-users-before.png
    ├── 02-admin-policy-attached-directly.png
    ├── 03-credential-report-page.png
    ├── 04-users-without-mfa.png
    ├── 05-root-account-check.png
    ├── 06-iam-users-after-cleanup.png
    ├── 07-administratoraccess-entities.png
    ├── 08-password-policy-after.png
    ├── 09-access-analyzer-settings.png
    ├── 10-access-analyzer-findings.png
    ├── 11-policy-simulator-before.png
    ├── 12-mfa-assigned-and-access-key.png
    ├── 13-permissions-after-fix.png
    ├── 14-access-key-deleted.png
    └── 15-policy-simulator-after.png
```

## 📊 Audit Summary

| # | Finding | Resource | Risk | Status |
|---|---|---|---|---|
| 1 | Full administrator access (`AdministratorAccess`) attached directly to a user | `audit-test-user` | 🔴 Critical | ✅ Fixed |
| 2 | Console users without MFA | `audit-test-user`, `audit_user`, `intern_user` | 🟠 High | ✅ Fixed |
| 3 | Access key created and never used | `audit-test-user` | 🟡 Medium | ✅ Fixed |
| 4 | Password policy needed hardening | Account | 🟡 Medium | ✅ Fixed |
| 5 | Permissions attached directly to a user instead of a group | `audit-test-user` | 🟢 Low | ⚠️ Partly fixed |
| 6 | Root account MFA and access keys | Root | – | ✅ Passed |
| 7 | External access (Access Analyzer) | Account | – | ✅ No findings |

---

## 🔍 Audit Steps and Evidence

### Step 1: List all IAM users

IAM → **Users** shows each user with its last activity, MFA status and password age. Three users were found: `audit_user`, `audit-test-user` and `intern_user`. None of them has MFA.

![IAM users before](screenshots/01-iam-users-before.png)

### Step 2: Review the permissions of `audit-test-user`

The user has the AWS managed policy **AdministratorAccess** and `IAMUserChangePassword`, both attached **directly** to the user.

![Admin policy attached directly](screenshots/02-admin-policy-attached-directly.png)

The policy page confirms that `audit-test-user` is the entity holding AdministratorAccess.

![AdministratorAccess entities](screenshots/07-administratoraccess-entities.png)

### Step 3: Prove the impact with the Policy Simulator

The IAM Policy Simulator shows that `audit-test-user` is **explicitly allowed** to run `S3:CreateBucket` and `S3:DeleteBucket` on any resource. A test account holding this access can create or destroy storage in the whole account.

![Policy simulator before](screenshots/11-policy-simulator-before.png)

### Step 4: Run the credential report

IAM → **Credential report** → **Download credentials report**.

![Credential report page](screenshots/03-credential-report-page.png)

The report was filtered in PowerShell to find users that have a console password but no MFA. All three users matched.

![Users without MFA](screenshots/04-users-without-mfa.png)

### Step 5: Check the root account

The same report shows the root user has MFA turned on and no active access keys, which is the correct setup.

![Root account check](screenshots/05-root-account-check.png)

### Step 6: Check external access with Access Analyzer

An external access analyzer (`account-analyzer`) was active with the current account as the zone of trust.

![Analyzer settings](screenshots/09-access-analyzer-settings.png)

At the time of the scan there were no findings, which means no resource in the analyzed region was shared outside the account.

![Analyzer findings](screenshots/10-access-analyzer-findings.png)

---

## 🛠️ Detailed Findings and Remediation

### Finding 1: Full administrator access on a user (Critical)

| | |
|---|---|
| **Issue** | `AdministratorAccess` (`"Action": "*"` on every resource) attached directly to `audit-test-user`. |
| **Risk** | A leaked password or key gives an attacker full control of the account. |
| **Fix** | Removed AdministratorAccess. The user was added to the group `read-only-group`, which carries **AmazonS3ReadOnlyAccess**. |
| **Verification** | The user now has S3 read-only access through the group. |

![Permissions after fix](screenshots/13-permissions-after-fix.png)

The Policy Simulator was run again. `CreateBucket` and `DeleteBucket` are now **denied** (implicit deny, because no statement allows them).

![Policy simulator after](screenshots/15-policy-simulator-after.png)

### Finding 2: Console users without MFA (High)

| | |
|---|---|
| **Issue** | Three users have a console password and no MFA device. |
| **Risk** | A stolen or guessed password is enough to sign in. |
| **Fix** | A passkey/security key was registered as the MFA device for `audit-test-user`. The unused legacy users `audit_user` and `intern_user` (45 to 46 days old, no recent activity) were removed, so only `audit-test-user` remains. |
| **Verification** | The MFA device is listed on the user, and the user list shows a single remaining user. |

![MFA assigned and access key](screenshots/12-mfa-assigned-and-access-key.png)
![IAM users after cleanup](screenshots/06-iam-users-after-cleanup.png)

### Finding 3: Unused access key (Medium)

| | |
|---|---|
| **Issue** | `audit-test-user` had an active access key whose "Last used" value was **None**. |
| **Risk** | Long-lived keys that are never used are still valid credentials and can leak without anyone noticing. |
| **Fix** | The access key was deleted. |
| **Verification** | The user now shows **Access keys (0)**. |

![Access key deleted](screenshots/14-access-key-deleted.png)

### Finding 4: Password policy (Medium)

| | |
|---|---|
| **Issue** | The account password policy needed strengthening. |
| **Fix** | Set a custom password policy as shown below. |

| Setting | Value |
|---|---|
| Minimum length | 14 characters |
| Character types | Uppercase, lowercase, number and non-alphanumeric required |
| Expiry | 90 days |
| Reuse prevention | Last 5 passwords |

![Password policy after](screenshots/08-password-policy-after.png)

### Finding 5: Policies attached directly to a user (Low)

Managing permissions per user does not scale and makes audits harder. The administrator policy was replaced by a group-based policy (`read-only-group`). The AWS managed `IAMUserChangePassword` policy is still attached directly to `audit-test-user`, which is acceptable for this single test user but should move to a group in a larger account.

---

## 🔄 Before and After

| Area | Before | After |
|---|---|---|
| Permissions of `audit-test-user` | AdministratorAccess (direct) | AmazonS3ReadOnlyAccess (via `read-only-group`) |
| Simulator: `s3:CreateBucket` / `s3:DeleteBucket` | Allowed | Denied |
| MFA on `audit-test-user` | None | Passkey / security key registered |
| Access keys on `audit-test-user` | 1 (never used) | 0 |
| Legacy users `audit_user`, `intern_user` | Present, no MFA | Removed |
| Password policy | Needed hardening | 14 characters, all character types, 90-day expiry, 5-password history |
| Root account | MFA on, no keys | Unchanged (already compliant) |

## 💡 Recommendations

- Require MFA for every human user, and consider an IAM policy that denies actions unless MFA is present.
- Use IAM Identity Center or roles with short-term credentials instead of long-lived access keys.
- Grant least privilege: start with read-only access and add permissions only when needed.
- Manage permissions through groups or roles, not directly on users.
- Review the credential report regularly and remove users and keys that are not in use for 90 days.
- Keep Access Analyzer enabled in every region in use, and review its findings.

## 🔒 Security of This Repository

- The AWS account ID, ARNs, MFA device identifier and access key ID are blurred in all screenshots.
- The test access key was deleted before publishing this report.
- The credential report CSV is not included in the repository.

## 📚 Key Learnings

- How to read the IAM credential report and filter it to find risky users.
- Why `AdministratorAccess` on a user is dangerous, and how the Policy Simulator proves it.
- The difference between an explicit allow and an implicit deny.
- Why unused access keys and users are a security risk.
- How Access Analyzer finds resources shared outside the account.
- Why permissions should be given through groups and roles with least privilege.

## 🏁 Conclusion

The IAM audit found over-privileged access, missing MFA, an unused access key and weak account settings. Each issue was fixed and verified, including a before-and-after Policy Simulator test that shows the administrator rights were removed. The audit made clear how a few small IAM mistakes can expose a whole AWS account, and how simple the fixes are.

---

**Made by Nihar Giniya** | Intern ID: CIS266 | CodTech IT Solutions
