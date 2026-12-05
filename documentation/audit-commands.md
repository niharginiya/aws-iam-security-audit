# Audit Commands

PowerShell commands used to analyse the IAM credential report
(IAM → Credential report → Download credentials report).

> Do not commit the CSV itself to GitHub. It contains account details.

```powershell
# Load the downloaded credential report
$r = Import-Csv .\credential-report.csv

# 1. Users that have a console password but no MFA
$r | Where-Object { $_.password_enabled -eq "true" -and $_.mfa_active -eq "false" } |
  Select-Object user, password_enabled, mfa_active

# 2. Root account check: MFA must be on, no access keys
$r | Where-Object { $_.user -eq "<root_account>" } |
  Select-Object user, mfa_active, access_key_1_active, access_key_2_active
```

## Results

| Check | Result |
|---|---|
| Users with console password and no MFA | `audit-test-user`, `audit_user`, `intern_user` |
| Root account MFA | Enabled (`true`) |
| Root account access keys | None (`false`, `false`) |
