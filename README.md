# WN10-AU-000580
# Windows 10 Vulnerability Management Lab: WN10-AU-000580

## Overview

This lab report documents the complete lifecycle of identifying, simulating, scanning, remediating, and verifying the STIG vulnerability **WN10-AU-000580 – Windows 10 must be configured to audit MPSSVC Rule-Level Policy Change Failures**. This exercise is conducted in a cloud-based lab environment using Azure and Tenable.

---

## Table of Contents

1. [Lab Setup](#lab-setup)
2. [Vulnerability Simulation](#vulnerability-simulation)
3. [Tenable Scan Configuration](#tenable-scan-configuration)
4. [Vulnerability Discovery](#vulnerability-discovery)
5. [Remediation](#remediation)
6. [Post-Remediation Verification](#post-remediation-verification)
7. [Security Rationale](#security-rationale)
8. [Screenshots](#screenshots)
9. [Cleanup Recommendations](#cleanup-recommendations)

---

## Lab Setup

### Azure VM Provisioning

- **OS**: Windows 10 (latest image)
- **VM Size**: Standard B2s or larger
- **Resource Group**: Use dedicated group for lab isolation and easier cleanup
- **Username/Password**: Use strong, unique credentials (do **not** use `labuser/Cyberlab123!`)
- **NSG Rules**:
  - Allow RDP (TCP/3389) from secure IP
  - Allow Tenable scanner IP
  - Deny all other unnecessary inbound traffic

### Initial VM Configuration

#### Disable Windows Firewall (for scanning only)

```shell
wf.msc
```

#### Enable Remote Access via Registry (for credentialed scans)

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## Vulnerability Simulation

### WN10-AU-000580

**Description**: The system must audit MPSSVC (Windows Firewall Service) Rule-Level Policy Change failures.

#### Simulate Vulnerability

Ensure the required auditing setting is not configured:

```powershell
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "AuditPolicyChangeFailures" -ErrorAction SilentlyContinue
```

📸 *Screenshot Placeholder: `1_simulate_registry_before.png`*

---

## Tenable Scan Configuration

### Template: Advanced Network Scan

- **Basic Settings**:
  - Enable Remote Registry
  - Enable Admin Shares
  - Enable Server Service

- **Discovery**:
  - Enable ping remote host
  - Fast network discovery
  - TCP full port range

- **Assessment**:
  - Use administrative credentials
  - Enable thorough testing

- **Compliance Audit**:
  - Select **DISA STIG – Microsoft Windows 10** as audit baseline

---

## Vulnerability Discovery

After running your scan, Tenable will flag:

- **Plugin ID** or Reference: `WN10-AU-000580`
- **Finding**: Audit policy for `MPSSVC Rule-Level Policy Change Failures` is not set properly.

📸 *Screenshot Placeholder: `2_discovery_tenable_scan.png`*

---

## Remediation

Apply the required STIG registry setting to enable auditing:

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "AuditPolicyChangeFailures" -Value 1
```

📸 *Screenshot Placeholder: `3_registry_remediation.png`*

---

## Post-Remediation Verification

1. Rerun Tenable scan to confirm the issue is resolved.
2. Or manually verify registry value:

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "AuditPolicyChangeFailures"
```

Expected Output:

```plaintext
AuditPolicyChangeFailures : 1
```

📸 *Screenshot Placeholder: `4_verification_scan_clean.png`*

---

## Security Rationale

Failing to audit firewall rule changes reduces visibility into potential tampering or misconfiguration of host-based protections. STIG mandates this to ensure that administrators can trace failed attempts to alter critical policy controls through Security logs.

Benefits of compliance:

- Improved log auditing
- Detection of unauthorized changes
- Meets regulatory audit requirements (STIG, NIST, HIPAA)

---

## Screenshots

| Step                        | Screenshot Placeholder            |
|-----------------------------|-----------------------------------|
| Vulnerability Simulated     | `1_simulate_registry_before.png`  |
| Discovery in Tenable        | `2_discovery_tenable_scan.png`    |
| Registry Fix Applied        | `3_registry_remediation.png`      |
| Rescan After Remediation    | `4_verification_scan_clean.png`   |

---

## Cleanup Recommendations

- Delete the Azure resource group to remove VM, NSG, NIC, and disks.
- Reset or rotate any lab credentials used.
- Export Tenable reports before deletion if needed for documentation.

---

## Notes

- **Vulnerability ID**: WN10-AU-000580
- **Vulnerability Category**: Audit Policy / STIG Compliance
- **Remediation Time**: <1 minute
- **System Restart**: Not required
- **Risk Level**: Medium

---
