# ZIBRA Inc. Access Control Policy

**Version**: 1.0  
**Date**: June 23, 2024  
**Classification**: Internal  
**Audience**: Security, IT, HR, Management  

---

## 1. Executive Summary

ZIBRA Inc. implements a Zero Trust access control model based on the principle of **least privilege**. Every user receives the minimum necessary permissions to perform their role. Access is enforced through:

- **Identity**: 100 users with department-based attributes
- **Groups**: Department groups driving access decisions
- **Roles**: Fine-grained Azure RBAC with custom roles
- **Audit**: Complete logging of all access changes

This policy aligns with **NIST SP 800-53 access control requirements** (AC-2, AC-3, AC-5, AC-6, AC-7) and **CIS Controls** for secure access management.

---

## 2. Scope

This policy applies to:
- ✅ All ZIBRA Inc. employees (100 users)
- ✅ All Azure cloud resources
- ✅ All Microsoft Entra ID identity services
- ✅ All access provisioning and management processes

This policy does NOT apply to:
- ❌ Third-party contractors (separate vendor access policy)
- ❌ External partners (separate B2B access policy)
- ❌ Production systems outside Azure (covered by separate policies)

---

## 3. Identity Management

### 3.1 User Lifecycle

**Account Creation**
- HR submits new hire request with: name, department, job title, start date
- IT creates account with format: `firstname.lastname@msanibrahim1gmail.onmicrosoft.com`
- IT sets attributes: department, job title, office location, phone, country
- IT adds user to department group: `SG-<Department>-AllEmployees`
- User receives temporary password (must change on first login)
- MFA enrollment required on first sign-in

**Account Maintenance**
- Department change: Update attribute → User auto-assigned to new department group
- Job title change: Update attribute → May trigger new role assignment
- Manager change: Update manager field (does not affect access)
- Quarterly review: Confirm access still needed (access review process)

**Account Offboarding**
- On last day of employment:
  - Revoke all group memberships (in batches)
  - Remove all role assignments
  - Disable account (do not delete)
- 30 days after disabling: Delete account (audit trail preserved)
- Rationale: Prevents accidental re-enablement, preserves compliance history

### 3.2 User Attributes (Directory Schema)

| Attribute | Values | Used For |
|---|---|---|
| Department | HR, Security, Finance, IT, Production | Group membership, audit |
| Job Title | Manager, Accountant, Engineer, Analyst, etc. | Role-based decisions |
| Office Location | New York, Boston, Remote | (Future: location-based CA) |
| Usage Location | US | License compliance |

**Attribute Governance**:
- HR owns department, job title accuracy
- IT owns technical attributes (phone, location, country)
- Monthly sync: HR provides list of active employees, IT validates attributes

---

## 4. Group-Based Access Control

### 4.1 Department Groups

Five static groups map to organizational departments:

| Group | Members | Assigned Resources | Role |
|---|---|---|---|
| SG-Finance-AllEmployees | 15 | rg-finance-prod-eus | Reader |
| SG-IT-AllEmployees | 22 | rg-it-dev-eus | Contributor |
| SG-Security-AllEmployees | 8 | audit/compliance resources | Reader |
| SG-Production-AllEmployees | 45 | rg-production-prod-eus | Reader |
| SG-HR-AllEmployees | 10 | HR management tools | Reader |

### 4.2 Membership Rules

**Static Groups** (current implementation):
- Manual addition by IT when user account created
- Manual removal during offboarding
- Updated in access reviews (quarterly)

**Future: Dynamic Groups** (requires P1 license):
```
SG-Finance-AllEmployees rule: user.department -eq "Finance"
→ Auto-membership when department attribute set
→ Auto-removal when attribute changes
```

### 4.3 Role-Based Groups (Future)

Once mature, add specialized groups:
- `SG-Finance-Approvers` (Finance managers)
- `SG-IT-Admins` (Infrastructure team)
- `SG-AllManagers` (Cross-org leadership)

---

## 5. Role-Based Access Control (RBAC)

### 5.1 Scope Hierarchy

Access is enforced at three levels:

```
Subscription Level (All users: Reader)
  ↓ All employees can view all resources
  
Resource Group Level (Department-specific)
  ├─ rg-finance-prod-eus: SG-Finance = Reader
  ├─ rg-it-dev-eus: SG-IT = Contributor
  └─ rg-production-prod-eus: SG-Production = Reader
  
Resource Level (Custom roles as needed)
  ├─ Role-IT-VMOperator: VM start/stop, no delete
  ├─ Role-Finance-ReportReader: Report read-only
  └─ Role-Production-EquipmentViewer: Equipment data read-only
```

### 5.2 Built-In Role Definitions

**Reader**
- Permissions: View resources only
- Cannot: Modify, delete, change access
- Assigned to: Finance, Security, Production, HR
- Risk Level: Low

**Contributor**
- Permissions: Create, read, modify resources
- Cannot: Delete, manage access
- Assigned to: IT team (dev environment only)
- Risk Level: Medium

**Owner**
- Permissions: All permissions including access management
- Cannot: Nothing (full control)
- Assigned to: Subscription admins only
- Risk Level: High

### 5.3 Custom Roles

**Role-IT-VMOperator**
- Purpose: IT staff can manage VMs without risk of deletion
- Allowed: start, stop, restart, view, modify VM config
- Denied: delete VMs
- Assigned to: SG-IT-AllEmployees
- Scope: rg-it-dev-eus only

---

## 6. Access Provisioning

### 6.1 Request Process

1. **Request Submission**: Employee's manager submits request via IT ticketing system
2. **Manager Approval**: Line manager verifies business need
3. **IT Review**: IT verifies role exists, user is in correct group
4. **Assignment**: IT assigns role to group (automatic inheritance for user)
5. **Notification**: User receives email with new access details
6. **Audit Log**: Complete request history logged

### 6.2 Approval Criteria

Access is **approved** when:
- ✅ User's department aligns with resource department
- ✅ User's job title supports the role
- ✅ Business justification provided by manager
- ✅ No role conflicts (separation of duties check)

Access is **denied** when:
- ❌ Cross-departmental access without explicit approval
- ❌ No business justification provided
- ❌ Role creates conflict of interest
- ❌ User has same access via different group

### 6.3 Approval Authority

| Access Level | Approver | Escalation |
|---|---|---|
| Standard (department-based) | Department manager | CISO if conflict |
| Elevated (Owner role, admin) | CISO/CTO | CEO |
| Custom role creation | CISO | CTO |

---

## 7. Access Reviews & Recertification

### 7.1 Frequency

- **Quarterly** (every 90 days): Department-wide reviews
- **Annual** (yearly): All access re-certification
- **Ad-hoc**: Upon request from security, after incidents

### 7.2 Review Process

1. Department manager receives list: "Here's who has access to your resources"
2. Manager reviews each person:
   - ✅ **Approve**: "Yes, John still needs this access"
   - ❌ **Deny**: "No, John left our team, revoke access"
3. Manager signs off on certification
4. IT executes approvals/denials
5. Audit log documents entire review

### 7.3 Escalation

If manager does not respond within 30 days:
1. Reminder email sent
2. After 45 days: Escalate to director
3. After 60 days: Access auto-revoked (principle of least privilege)

---

## 8. Audit Logging & Compliance

### 8.1 Auditable Events

Every identity action is logged:

| Event | Details Logged |
|---|---|
| User creation | Timestamp, user, creator, attributes, result |
| User modification | What changed, when, by whom |
| User deletion | Timestamp, user deleted, by whom, reason |
| Group membership change | User added/removed, group, when, by whom |
| Role assignment | Principal, role, scope, when, by whom |
| Access review | Approver, approvals/denials, timestamp |

### 8.2 Log Retention

- **Live logs** (searchable): 30 days
- **Archive logs** (cold storage): 7 years
- **Rationale**: NIST, SEC, SOC 2 require 7-year retention

### 8.3 Log Access

- **Who can access logs**: CISO, Auditors, Compliance team
- **Access is audited**: Every log access itself is logged
- **Immutable**: Logs cannot be modified or deleted (compliance requirement)

### 8.4 Compliance Reporting

**Monthly Report**:
- New accounts created (count, departments)
- Accounts deleted (count, departments)
- Role assignments made
- Denials (reasons)
- Any access conflicts

**Quarterly Report**:
- Access review completion rate
- Accounts with no recent review
- High-risk access (Owner role usage)
- Policy violations (if any)

---

## 9. NIST SP 800-53 Alignment

### AC-2: Account Management
- ✅ User accounts established with appropriate attributes
- ✅ Account lifecycle documented and logged
- ✅ Quarterly access reviews conducted
- ✅ Audit logs retained for compliance

**Status**: COMPLIANT

### AC-3: Access Enforcement
- ✅ Access control decisions enforced via RBAC
- ✅ Role assignments scoped to minimum necessary
- ✅ All assignments logged with context
- ✅ Approval workflows documented

**Status**: COMPLIANT

### AC-5: Access Restrictions (Separation of Duties)
- ✅ Department groups prevent cross-departmental access
- ✅ Role conflicts checked before assignment
- ✅ Incompatible roles prevented by policy
- ✅ Audit logs document separation enforcement

**Status**: COMPLIANT

### AC-6: Least Privilege
- ✅ Custom roles exclude unnecessary permissions
- ✅ Role scopes limited to specific resource groups
- ✅ Temporary access mechanisms (PIM when licensed)
- ✅ Regular reviews remove unnecessary access

**Status**: COMPLIANT

### AU-2: Audit Logging
- ✅ Auditable events defined (see Section 8.1)
- ✅ All events logged with complete context
- ✅ Logs retained for 7 years
- ✅ Logs are immutable (cannot be modified)

**Status**: COMPLIANT

---

## 10. Policy Review & Updates

### 10.1 Review Schedule
- **Annual**: Full policy review
- **Quarterly**: Review additions (new groups, roles)
- **As-needed**: Incident-driven updates

### 10.2 Version Control
```
Version 1.0 | June 23, 2024 | Initial publication
```

### 10.3 Stakeholder Sign-off
- [ ] CFO (Finance impact)
- [ ] CISO (Security approves)
- [ ] CTO (Technology feasibility)
- [ ] Legal (Compliance, liability)
- [ ] HR (Employment law)

---

## 11. Exceptions & Appeals

### 11.1 Requesting an Exception

If normal access rules don't fit your need:
1. Submit exception request to CISO with:
   - What access you need (be specific)
   - Why normal rules don't apply
   - How long you need it
   - Business justification
2. CISO reviews within 5 business days
3. If approved: Limited-duration access (max 30 days)
4. Exceptions logged separately (auditable)

### 11.2 Denied Access Appeal

If your access request is denied:
1. You receive written explanation
2. You have 10 days to appeal to CISO
3. Appeal must include additional justification
4. CISO's decision is final
5. All appeals logged

---

## 12. Violations & Enforcement

### 12.1 Policy Violations

Examples:
- ❌ Using someone else's account
- ❌ Sharing passwords
- ❌ Accessing resources outside assigned scope
- ❌ Attempting privilege escalation
- ❌ Circumventing access controls

### 12.2 Consequences

**First violation**: Written warning + awareness training  
**Second violation**: Suspension of access (temporary)  
**Third violation**: Disciplinary action up to termination  
**Security breach**: Immediate account suspension + investigation  

---

## Conclusion

ZIBRA Inc.'s access control policy implements industry-standard security practices:
- **Identity-first**: Every user, attribute, group is managed
- **Least privilege**: Each user gets minimum necessary access
- **Audit-driven**: All actions logged and reviewed
- **Compliance-focused**: Aligned with NIST SP 800-53
- **Operationally sound**: Clear processes, regular reviews

This policy supports ZIBRA's commitment to secure, compliant identity and access management.

---

**Questions?** Contact: CISO (security@zibra.com)
