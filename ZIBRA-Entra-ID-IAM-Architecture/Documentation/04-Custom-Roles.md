# 04 — Custom Roles: Granular Permission Control

## Why Custom Roles?

Built-in roles are too broad:
- **Contributor**: Can do everything except delete and manage access
- **Reader**: Can do nothing except view

What if you want: **"IT can start/stop VMs but NOT delete them"?**

Answer: Create a custom role with only those specific permissions.

## Role-IT-VMOperator

**Purpose**: Allow IT staff to manage VM lifecycle without risk of deletion

**Allowed Actions**:
```
✅ Microsoft.Compute/virtualMachines/read          (view VMs)
✅ Microsoft.Compute/virtualMachines/write         (modify config)
✅ Microsoft.Compute/virtualMachines/start/action  (power on)
✅ Microsoft.Compute/virtualMachines/powerOff/action (power off)
✅ Microsoft.Compute/virtualMachines/restart/action (restart)
```
![alt text](image-4.png)

**Explicitly Denied**:
```
✗ Microsoft.Compute/virtualMachines/delete         (cannot delete)
```

**Business Logic**:
- Developers can test VMs (start/stop)
- Can't accidentally destroy production infrastructure
- Junior IT staff have guardrails

**Assignment**:
```
Principal: SG-IT-AllEmployees
Role: Role-IT-VMOperator
Scope: rg-it-dev-eus (dev only, not production)
```

## Creating Custom Roles (Process)

1. **Identify the need**: "What can role X do?"
2. **Map to permissions**: Find Azure permission names (e.g., Microsoft.Compute/virtualMachines/delete)
3. **Define allowed**: What actions are permitted?
4. **Define denied**: What actions are explicitly blocked?
5. **Create in Azure**: Portal or PowerShell
6. **Test**: Verify role works as expected
7. **Document**: Why this role exists, what it does
8. **Assign**: Grant to principal (user/group) at scope

## NIST Compliance

### NIST AC-6: Least Privilege

**Requirement**: Grant only minimum necessary permissions, no more.

**ZIBRA Evidence**:
- ✅ Custom role excludes delete operations (principle of least privilege)
- ✅ Role scoped to dev environment only (not production)
- ✅ Explicitly denies dangerous actions (delete)
- ✅ Reduces risk of accidental resource destruction

**Compliance Status**: ✅ COMPLIANT

## Key Takeaway

Custom roles are the **most powerful tool for enforcing least privilege**. They let you say exactly what someone can and cannot do, with no extra permissions.
