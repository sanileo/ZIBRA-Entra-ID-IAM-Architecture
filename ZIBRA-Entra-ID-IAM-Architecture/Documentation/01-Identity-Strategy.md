# 01 — Identity Strategy: User Lifecycle & Attribute Design

## Overview

ZIBRA Inc. identity strategy is built on **attribute-based identity**. Every user carries metadata (department, job title, location) that drives access decisions. This enables scalable, compliance-friendly access control.

## User Lifecycle

### Creation Phase

**Input**: HR submits new hire: John Smith, Finance Department, Accountant role, New York office

**Process**:
1. Admin creates user account: `john.smith@msanibrahim1gmail.onmicrosoft.com`
2. Set attributes:
   - Department: Finance
   - Job Title: Accountant
   - Office Location: New York
   - Mobile Phone: +1 201-555-XXXX
   - Usage Location: US
3. Set temporary password (user changes on first login)
4. Assign to `SG-Finance-AllEmployees` group (manual or dynamic)![alt text](image-5.png)

**Result**: User has Reader access to Finance resources automatically

**Audit Evidence**:
```
2024-06-23 14:30 | Core Directory | UserManagement | Add user | john.smith@... | Success
2024-06-23 14:30 | Core Directory | GroupManagement | Add member to group | john.smith added to SG-Finance-AllEmployees | Success
```

### Active Phase

**Monitoring**: Quarterly access reviews
- Confirm user still needs current access
- Identify any access creep (extra permissions accumulated)
- Document business justification

**Changes During Employment**:
- Promotion: Update job title → May add to management group
- Lateral move: Update department → Auto-removed from old group, added to new
- Manager change: No attribute change needed (manager field separate)

**Audit Evidence**:
```
2024-09-15 10:00 | Core Directory | UserManagement | Update user | john.smith | Department changed: Finance→IT | Success
2024-09-15 10:02 | Core Directory | GroupManagement | Remove member from group | john.smith removed from SG-Finance-AllEmployees | Success
2024-09-15 10:03 | Core Directory | GroupManagement | Add member to group | john.smith added to SG-IT-AllEmployees | Success
```

### Offboarding Phase

**Process** (when john.smith leaves company):
1. Remove all group memberships
2. Revoke all role assignments
3. Disable account (30-day retention period)
4. Delete account (after 30 days)

**Rationale**: 
- Never delete immediately (audit trail preservation)
- 30-day retention allows recovery from mistakes
- Complete audit of all access removal

**Audit Evidence**:
```
2024-12-15 09:00 | Core Directory | GroupManagement | Remove member from group | john.smith removed from SG-IT-AllEmployees | Success
2024-12-15 09:01 | Core Directory | RoleManagement | Remove role assignment | john.smith removed from Contributor role on rg-it-dev-eus | Success
2024-12-15 09:02 | Core Directory | UserManagement | Update user | john.smith account disabled | Success
2025-01-15 09:00 | Core Directory | UserManagement | Delete user | john.smith permanently deleted | Success
```

## User Attributes (Directory Schema)

Every ZIBRA user has these attributes:

| Attribute | Example | Used For |
|---|---|---|
| **Display Name** | John Smith | User recognition in lists |
| **User Principal Name** | john.smith@msanibrahim1gmail.onmicrosoft.com | Unique identifier, sign-in |
| **Given Name** | John | Directory lookup |
| **Surname** | Smith | Directory lookup |
| **Department** | Finance | **Group membership, access decisions** |
| **Job Title** | Accountant | **Role-based access, reporting structure** |
| **Office Location** | New York | **Location-based access control (future)** |
| **Mobile Phone** | +1 201-555-0314 | Contact information |
| **Usage Location** | US | License compliance, Conditional Access |

### Critical Attributes for Access Control

**1. Department** (drives group membership)
```
Values: HR, Security, Finance, IT, Production

Example Usage:
- SG-Finance-AllEmployees: user.department -eq "Finance"
- SG-IT-AllEmployees: user.department -eq "IT"
```

**2. Job Title** (enables fine-grained roles)
```
Examples: Manager, Accountant, Engineer, Analyst, Operator

Example Usage:
- SG-Finance-Approvers: department == "Finance" AND jobTitle contains "Manager"
- SG-AllManagers: jobTitle contains "Manager"
```

## Naming Conventions

### User Accounts
```
Format: firstname.lastname@msanibrahim1gmail.onmicrosoft.com
Examples:
  - maria.garcia@msanibrahim1gmail.onmicrosoft.com (HR Manager)
  - robert.miller@msanibrahim1gmail.onmicrosoft.com (IT Director)
  - patricia.wong@msanibrahim1gmail.onmicrosoft.com (CFO)

Admin Accounts (separate):
  - adm.breakglass1@msanibrahim1gmail.onmicrosoft.com (emergency access)
  - adm.globaladmin@msanibrahim1gmail.onmicrosoft.com (shared admin, avoided)
```

**Why this format?**
- Consistent with industry standard (firstname.lastname)
- Easy to guess (users know their own email)
- Works for directory lookups
- Distinguishes admins (adm. prefix)

## Bulk Import Process

### CSV Template
```
displayName | userPrincipalName | givenName | surname | department | jobTitle | officeLocation | mobilePhone | usageLocation
Maria Garcia | maria.garcia@msanibrahim1gmail.onmicrosoft.com | Maria | Garcia | HR | HR Manager | New York | +1 201-555-0101 | US
David Chen | david.chen@msanibrahim1gmail.onmicrosoft.com | David | Chen | Security | Chief Security Officer | New York | +1 201-555-0201 | US
```

### Import Method (Free Tier)
1. Prepare CSV with required columns
2. Microsoft Entra ID > Bulk operations > Bulk import
3. Upload CSV
4. System creates users with attributes
5. Audit logs all creations

### Results for ZIBRA
- **100 users created** in ~5 minutes
- **100% success rate** (all users active)
- **All attributes populated** (department, job title, phone, etc.)
- **Complete audit trail** (when, by whom, status for each user)

## NIST Compliance

### NIST AC-2: Account Management

**Requirement**: Establish and maintain authorized user accounts with appropriate attribute assignments.

**ZIBRA Evidence**:
- ✅ User creation process documented
- ✅ All users have department attribute (drives access control)
- ✅ All users have job title (enables role-based decisions)
- ✅ Audit logs show creation, modification, deletion
- ✅ 30-day retention before final deletion

**Compliance Status**: ✅ COMPLIANT

---

## Summary

ZIBRA's identity strategy is:
1. **Attribute-driven** — Every user has department, job title, location
2. **Audit-logged** — Every lifecycle phase documented
3. **Scalable** — Bulk import for 100s of users, not manual creation
4. **Compliant** — Meets NIST AC-2 requirements
5. **Future-proof** — Ready for dynamic groups, Conditional Access once licensed
