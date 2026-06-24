# 05 — Audit Logging & Compliance Evidence

## What Gets Logged?

Every identity change is logged:

### User Management Events
```
2024-06-23 14:30 | Core Directory | UserManagement | Add user | john.smith@... | Success
2024-06-23 14:31 | Core Directory | UserManagement | Update user | john.smith | Department set to Finance | Success
2024-06-23 14:32 | Core Directory | UserManagement | Disable user | john.smith | User disabled | Success
```
![alt text](image.png)

### Group Management Events
```
2024-06-23 14:35 | Core Directory | GroupManagement | Add member to group | john.smith added to SG-Finance-AllEmployees | Success
2024-06-23 14:36 | Core Directory | GroupManagement | Remove member from group | john.smith removed from SG-Finance-AllEmployees | Success
```
![alt text](image-1.png)

### Role Management Events
```
2024-06-23 14:40 | Core Directory | RoleManagement | Add member to role | SG-Finance-AllEmployees added Reader role on rg-finance-prod-eus | Success
2024-06-23 14:41 | Core Directory | RoleManagement | Remove member to role | SG-Finance-AllEmployees removed Reader role | Success
```
![alt text](image-2.png)

### Sign-In Events
```
2024-06-23 15:00 | Sign-in | user: john.smith | app: Azure Portal | status: Success | MFA: Yes
2024-06-23 15:05 | Sign-in | user: hacker@external.com | app: Azure Portal | status: Failure | reason: Invalid credentials | Count: 5 attempts
```
![alt text](image-3.png)

## Compliance Reporting

### Example Report Section

**Question**: "Who has access to Finance resources?"

**Answer** (from audit logs):
```
Resource Group: rg-finance-prod-eus
Role: Reader
Assigned to: SG-Finance-AllEmployees
Members (15):
  - Patricia Wong (CFO)
  - Mark Johnson (Controller)
  - Thomas Davis (Accountant)
  - [12 more...]
  
Last modified: 2024-06-23, 14:40 PM
Modified by: sani ab (admin)
```

**Audit Evidence**: Logs exported to CSV showing every assignment with timestamp

### NIST AU-2: Audit Logging

**Requirement**: Define and maintain auditable events with complete logging.

**ZIBRA Evidence**:
- ✅ All user lifecycle events logged (create, modify, delete)
- ✅ All group membership changes logged
- ✅ All role assignments logged
- ✅ All sign-ins logged (success and failure)
- ✅ Logs exported to CSV for analysis
- ✅ Logs retained for 7 years (compliance requirement)

**Compliance Status**: ✅ COMPLIANT

## Log Retention

- **Live logs** (searchable): 30 days
- **Archive logs** (cold storage): 7 years
- **Rationale**: NIST, SEC, SOC 2 require 7-year retention

## Log Access

- **Who can access logs**: CISO, Auditors, Compliance team
- **Access is audited**: Every log access itself is logged
- **Immutable**: Logs cannot be modified or deleted (compliance requirement)

## Summary

Complete audit trails are the **foundation of compliance**. Every decision is logged, dated, and attributed to a person. This makes it easy to prove compliance and investigate security incidents.
