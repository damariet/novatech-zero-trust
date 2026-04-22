# Zero Trust Access Gateway
### Identity-based access controls for NovaTech Solutions using Microsoft Entra ID P2

**NovaTech Solutions — Zero Trust Security Lab**  
Built by Damarie Tholley | April 2026

---

## What This Project Does

This project implements a full Zero Trust identity architecture for a simulated 20-person company. Built on top of a hybrid identity foundation (AD + Entra Connect Sync), it adds location-aware access controls, role-based group policies, advanced session controls, and compliance enforcement — mirroring how enterprise security teams deploy Conditional Access in production.

**Zero Trust principle:** Never trust, always verify. Every access request is evaluated based on who the user is, what group they belong to, where they are signing in from, and what they are trying to access — not simply whether they are inside a network perimeter.

---

## Architecture

```
NovaTech Solutions — Zero Trust Identity Layer
═══════════════════════════════════════════════

Named Locations          Security Groups         Conditional Access
─────────────────        ───────────────         ──────────────────
NovaTech HQ             NovaTech-IT             Policy 1  MFA all users
  174.172.x.x/32   →   NovaTech-Engineering →  Policy 2  Block legacy auth
NovaTech VPN            NovaTech-HR             Policy 3  Block high risk locations
  10.10.10.0/24                                 Policy 4  MFA for IT group
Blocked Regions                                 Policy 5  HR sign-in frequency
  Russia, China,                                Policy 6  Terms of use
  Iran, N. Korea                                Policy 7  Block HR downloads

All 7 policies in report-only mode
```

---

## What Was Built

### Phase 1 — Named Locations & Network Zones

Three named locations define NovaTech's network boundaries and feed into Conditional Access policies for location-aware decisions.

| Location | Type | Trusted | Purpose |
|---|---|---|---|
| NovaTech HQ | IP ranges (`174.172.x.x/32`) | Yes | Corporate office network — lower risk sign-ins |
| NovaTech VPN | IP ranges (`10.10.10.0/24`) | No | Remote workers via VPN — known but not fully trusted |
| Blocked Regions | Countries (RU, CN, IR, KP) | N/A | No business operations — all sign-ins suspicious |

**Policy 3 update:** Refined from a broad block to precise logic — apply the block to all locations, exclude NovaTech HQ and VPN. This changed the policy from a blunt instrument to a targeted, business-justified control.

---

### Phase 2 — Security Groups & Role-Based Access

Three Global Security groups were created in on-premises Active Directory, populated with users, and synced to Entra ID via delta sync cycle.

```powershell
# Force immediate sync after creating groups
Start-ADSyncSyncCycle -PolicyType Delta
# Result: Success
```

| Group | Members | Risk Profile | Policy applied |
|---|---|---|---|
| NovaTech-IT | Alex Smith, IT Admin | Highest — admin access to all systems | Stricter MFA (Policy 4) |
| NovaTech-Engineering | Bob Jones, Mike Chen | Medium — development resources | Standard controls |
| NovaTech-HR | Jane Doe, John Doe, Sara Lee | Sensitive data — payroll and records | Session + download controls |

**Why groups matter for Zero Trust:** Without groups every policy applies to everyone equally — blunt and inflexible. Groups allow least-privilege targeting: IT admins get stricter controls because a compromised IT credential does the most damage. HR gets different controls because their risk is data leakage not privilege escalation.

---

### Phase 3 — Advanced Conditional Access Policies

#### Policy 4 — Require MFA for NovaTech-IT
```
Users:   NovaTech-IT group
Apps:    All resources
Grant:   Require multifactor authentication
Mode:    Report-only
Reason:  IT admins have the highest privilege level.
         A compromised IT credential can affect the entire organization.
```

#### Policy 5 — HR Sign-in Frequency
```
Users:   NovaTech-HR group
Apps:    All resources
Session: Sign-in frequency — 8 hours (periodic reauthentication)
Mode:    Report-only
Reason:  HR handles payroll and employee records. Requiring reauthentication
         every 8 hours limits damage if an HR user leaves a session open
         on an unattended device.
```

#### Policy 6 — Terms of Use Enforcement
```
Users:   All users
Apps:    All resources
Grant:   Require Terms of Use (NovaTech Acceptable Use Policy PDF)
Mode:    Report-only
Reason:  Organizations cannot hold employees accountable for misuse if
         employees were never required to acknowledge the rules.
         Terms of Use creates the legal and compliance foundation.
```

#### Policy 7 — Block Downloads on Unmanaged Devices for HR
```
Users:   NovaTech-HR group
Apps:    All resources
Session: Use Conditional Access App Control — Block downloads
Mode:    Report-only
Reason:  HR users may access cloud apps from personal devices. Allowing
         downloads to unmanaged devices creates data leak risk. This policy
         lets HR view files in the browser without local copies on
         personal computers.
```

---

## Complete Policy Inventory

| # | Policy Name | Scope | Control | Zero Trust Pillar |
|---|---|---|---|---|
| 1 | Require MFA for All Users | All users | Require MFA | Verify explicitly |
| 2 | Block Legacy Authentication | All users | Block access | Assume breach |
| 3 | Block High Risk Locations | All users | Block access | Assume breach |
| 4 | Require MFA for NovaTech-IT | NovaTech-IT | Require MFA | Least privilege |
| 5 | HR Sign-in Frequency | NovaTech-HR | 8hr re-auth | Assume breach |
| 6 | Terms of Use Enforcement | All users | Require ToU | Verify explicitly |
| 7 | Block Downloads for HR | NovaTech-HR | Block downloads | Least privilege |

**All 7 policies deployed in report-only mode** — industry best practice before enforcement. Evaluated against real sign-in traffic without blocking anyone.

---

## What If Tool Verification

Used the Entra ID What If tool to simulate policy evaluation before enforcement:

```
User: Damarie Tholley
IP:   8.8.8.8 (outside NovaTech HQ)
Apps: All cloud apps

Results:
  Policy 1 - Require MFA for All Users     → Would require MFA
  Policy 3 - Block High Risk Locations     → Would evaluate location block
  Policy 6 - Terms of Use Enforcement      → Would require ToU acceptance
```

This confirms policies are targeting the right users under the right conditions before any enforcement is turned on.

---

## Zero Trust Pillars Applied

| Pillar | Implementation |
|---|---|
| **Verify explicitly** | Every sign-in evaluated against CA policies regardless of location. MFA required for all users. |
| **Least privilege** | Groups separate IT, Engineering, and HR. Each group has policies matching their role and risk. |
| **Assume breach** | Legacy auth blocked. High-risk countries blocked. Session limits reduce exposure window. |
| **Identity as perimeter** | Named Locations + group membership + app target evaluated on every request. |

---

## Prerequisites

- Microsoft Entra ID P2 license (30-day free trial available)
- Existing hybrid identity setup (AD DS + Entra Connect Sync)
- Global Administrator role in Entra ID tenant
- Synced security groups from on-premises AD

---

## Interview Talking Points

**"What is Zero Trust?"**
Zero Trust is a security model that says you never automatically trust anything — not a device, a network, or even a user already inside the corporate network. Every access request gets verified based on identity, device health, location, and behavior. Identity becomes the new perimeter.

**"Why report-only mode?"**
Report-only evaluates every sign-in and logs what the policy would have done without enforcing anything. It lets you see real-world impact before flipping the switch. In production you run report-only for 1-2 weeks, review the logs, fix any issues, then enforce.

**"Why did you target HR differently from IT?"**
Different risk profiles. IT admins have elevated privileges — a compromised IT credential can cause the most damage so stricter MFA applies. HR handles sensitive personal data — their risk is data leakage not privilege escalation, so session frequency limits and download blocking apply instead.

---

## Part of a Larger Lab Series

1. **Hybrid Identity** — Active Directory + Microsoft Entra ID + Entra Connect Sync
2. **Zero Trust Access Gateway** ← you are here
3. **Automated User Lifecycle** — PowerShell onboarding, offboarding, compliance reporting

---

*Built as part of a hands-on enterprise IT homelab. All company names and user data are fictional.*
