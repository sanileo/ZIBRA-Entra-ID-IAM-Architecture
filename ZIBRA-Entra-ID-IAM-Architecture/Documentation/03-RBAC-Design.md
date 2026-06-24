# 03 — RBAC Design: Role-Scope-Principal Model

## The RBAC Formula

```
Access = Role + Principal + Scope

Broken down:

ROLE: What can they do?
  - Reader (view only)
  - Contributor (create, modify, no delete)
  - Owner (full permissions)

PRINCIPAL: Who is it?
  - User (individual account)
  - Group (collection of users) ← ZIBRA uses this
  - Service Principal (automated account)

SCOPE: Where can they do it?
  - Subscription (entire org)
  - Resource Group (logical container)
  - Resource (specific VM, storage account, etc.)
```

## Scope Hierarchy

Azure uses inheritance: higher scopes cascade down.

```
Subscription Level
    ↓ (inherits down)
Resource Group Level
    ↓ (inherits down)
Resource Level
```

### ZIBRA Scope Architecture

```
Subscription: msanibrahim1gmail (all ZIBRA resources)
├─ rg-finance-prod-eus
│   ├─ SG-Finance-AllEmployees = Reader (15 users get Reader)
│   └─ Role-Finance-ReportReader = custom role (read reports only)
│
├─ rg-it-dev-eus
│   ├─ SG-IT-AllEmployees = Contributor (22 users can create/modify)
│   └─ Role-IT-VMOperator = custom role (VM management only)
│
└─ rg-production-prod-eus
    ├─ SG-Production-AllEmployees = Reader (45 users read-only)
    └─ Role-Production-EquipmentViewer = custom role (equipment data only)
```

## Built-In Role Details

### Reader
- **What**: View resources (read-only)
- **Cannot**: Create, modify, delete, change access
- **Use case**: Finance viewing reports, Production viewing equipment status
- **Risk**: Low (read-only)

### Contributor
- **What**: Create, modify, and manage resources
- **Cannot**: Delete, change role assignments
- **Use case**: IT developers building infrastructure
- **Risk**: Medium (can modify, but can't delete)

### Owner
- **What**: Full permissions including access management
- **Cannot**: Nothing (full control)
- **Use case**: Subscription admins only
- **Risk**: High (full control)

## Role Assignments in ZIBRA

| Principal | Role | Scope | Business Justification |
|---|---|---|---|
| SG-Finance-AllEmployees | Reader | rg-finance-prod-eus | Access to Finance reporting |
| SG-IT-AllEmployees | Contributor | rg-it-dev-eus | Create/manage dev infrastructure |
| SG-Production-AllEmployees | Reader | rg-production-prod-eus | View equipment, operations data |
| SG-AllEmployees | Reader | Subscription | Organizational visibility |

## NIST Compliance

### NIST AC-3: Access Enforcement

**Requirement**: Enforce authorized access decisions based on policy.

**ZIBRA Evidence**:
- ✅ Every role assignment logged with timestamp
- ✅ Role assignments show who (SG-Finance), what (Reader), where (rg-finance-prod-eus)
- ✅ Audit trail shows approval/denial history
- ✅ Scope hierarchy enforces single source of truth

**Compliance Status**: ✅ COMPLIANT

### NIST AC-6: Least Privilege

**Requirement**: Grant only minimum necessary permissions.

**ZIBRA Evidence**:
- ✅ Finance = Reader (not Contributor, not Owner)
- ✅ IT = Contributor on DEV only (not PROD)
- ✅ Custom roles remove unnecessary permissions
- ✅ No user has Owner role except admins

**Compliance Status**: ✅ COMPLIANT
