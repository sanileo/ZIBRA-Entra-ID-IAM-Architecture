# 02 — Group Strategy: Department-Based Access Control

## Overview

Groups are **the lever** for access control. Instead of assigning permissions to individual users, we assign permissions to groups. When a user joins a group, they inherit all group permissions. This scales from 10 users to 10,000 without manual changes.

## Group Architecture

### Department Groups (Static)

Five groups map 1:1 to ZIBRA departments:

| Group Name | Members | Primary Function | Azure Roles |
|---|---|---|---|
| **SG-Finance-AllEmployees** | 15 | Finance team access | Reader on rg-finance-prod-eus |
| **SG-IT-AllEmployees** | 22 | IT team access | Contributor on rg-it-dev-eus |
| **SG-Security-AllEmployees** | 8 | Security team access | Auditor (read logs) |
| **SG-Production-AllEmployees** | 45 | Production ops access | Reader on rg-production-prod-eus |
| **SG-HR-AllEmployees** | 10 | HR team access | Reader on subscriptions |
![alt text](image-6.png)

### Membership Assignment

**Method**: Manual addition during user creation (free tier compatible)

**Process**:
1. User created: john.smith, Department = Finance
2. Admin searches: "All Finance users"
3. Adds john.smith to SG-Finance-AllEmployees
4. Result: john.smith inherits Reader role on Finance resources

**In Production** (with P1 license):
```
Dynamic Rule: user.department -eq "Finance"
Result: Automatic membership, zero manual work
```

## Naming Convention

```
Format: SG-<Department>-<Purpose>

Examples:
  SG-Finance-AllEmployees       (all Finance staff)
  SG-IT-AllEmployees            (all IT staff)
  SG-Security-AllEmployees      (all Security staff)
  SG-Production-AllEmployees    (all Production staff)
  SG-HR-AllEmployees            (all HR staff)
  
Future Additions (role-based):
  SG-Finance-Approvers          (Finance managers only)
  SG-IT-Admins                  (IT infrastructure team)
  SG-AllManagers                (cross-org managers)
```

**Why "SG-"?** "Security Group" prefix clearly identifies access control groups (vs. distribution lists, M365 groups, etc.)

## Access Model: Group → Role → Scope

### Finance Example

```
User: john.smith
  ↓
Group: SG-Finance-AllEmployees (15 members)
  ↓
Role: Reader (inherited from group)
  ↓
Scope: rg-finance-prod-eus (Finance resource group)
  
Result: john.smith can READ Finance resources, but NOT modify
```

### IT Example

```
User: robert.miller
  ↓
Group: SG-IT-AllEmployees (22 members)
  ↓
Role: Contributor (inherited from group)
  ↓
Scope: rg-it-dev-eus (IT development RG)
  
Result: robert.miller can CREATE/MODIFY resources in IT dev, but not Production
```

## NIST Compliance

### NIST AC-5: Access Restrictions (Separation of Duties)

**Requirement**: Enforce separation of duties. No user should have conflicting access.

**Example Conflict** (not allowed in ZIBRA):
- john.smith (Finance) should NOT have modify access to Finance systems
- jane.doe (IT) should NOT have access to Finance systems
- Only Finance team can manage Finance resources

**ZIBRA Evidence**:
- ✅ Groups prevent cross-departmental access
- ✅ Finance group assigned only to Finance resources
- ✅ IT group assigned only to IT resources
- ✅ Audit logs show no role conflicts

**Compliance Status**: ✅ COMPLIANT
