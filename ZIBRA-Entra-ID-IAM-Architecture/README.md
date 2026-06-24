# ZIBRA Inc. — Microsoft Entra ID & Azure IAM Architecture

A comprehensive, production-ready Identity and Access Management (IAM) implementation for a fictional 100-person organization using Microsoft Entra ID and Azure RBAC.

## 📋 Project Overview

This portfolio project demonstrates enterprise-grade IAM design across the complete lifecycle:

- **Identity Management**: 100 user accounts with department attributes
- **Group Strategy**: Department-based groups for scalable access control
- **RBAC Architecture**: Built-in and custom roles with scope hierarchy
- **Access Control**: Fine-grained permissions based on job function
- **Compliance**: Complete audit trails mapped to NIST SP 800-53 controls
- **Security**: Separation of duties, least privilege principle

## 🏢 ZIBRA Inc. — The Scenario

A hypothetical 100-person company across 5 departments:

| Department | Headcount | Manager | Key Access Requirements |
|---|---|---|---|
| **HR** | 10 | Maria Garcia | Employee data, recruitment tools |
| **Security** | 8 | David Chen | Compliance, risk management, audits |
| **Finance** | 15 | Patricia Wong | Financial systems, reports (read-only) |
| **IT** | 22 | Robert Miller | Infrastructure, cloud resources (modify) |
| **Production** | 45 | Carlos Ramos | Equipment, operations (read-only) |

## 🎯 What's Implemented

### Identity Foundation
✅ 100 users bulk-imported with department, job title, location attributes  
✅ 5 department-based groups for access control  
✅ User lifecycle management with audit logging  

### Access Control (RBAC)
✅ 3 resource groups (Finance, IT, Production)  
✅ Built-in roles assigned (Reader, Contributor, Owner)  
✅ Scope hierarchy: Subscription → Resource Group → Resource  
✅ Custom roles with granular permissions (Role-IT-VMOperator)  

### Compliance & Audit
✅ Complete audit trail of all identity changes  
✅ User creation logs (100% success rate)  
✅ Group membership logs  
✅ Role assignment logs  
✅ NIST SP 800-53 control mapping (AC-2, AC-3, AC-5, AC-6, AU-2)  

## 📁 Repository Structure

```
ZIBRA-Entra-ID-Masterclass/
├── README.md (this file)
├── Documentation/
│   ├── 01-Identity-Strategy.md (User lifecycle, attributes)
│   ├── 02-Group-Strategy.md (Dynamic vs static, naming conventions)
│   ├── 03-RBAC-Design.md (Role hierarchy, scope, assignments)
│   ├── 04-Custom-Roles.md (Role-IT-VMOperator design)
│   ├── 05-Audit-Logging.md (Compliance evidence)
│   └── Access-Control-Policy.md (Enterprise policy document)
├── Diagrams/
│   ├── IAM-Architecture.png (Users → Groups → Roles → Resources)
│   └── Scope-Hierarchy.png (Subscription/RG/Resource structure)
├── Screenshots/
│   ├── users-bulk-import.png
│   ├── groups-created.png
│   ├── rbac-finance-group.png
│   ├── custom-role-vmoperator.png
│   └── audit-logs-evidence.png
├── Compliance-Evidence/
│   ├── Audit-Logs-User-Creation.csv
│   ├── Audit-Logs-Group-Management.csv
│   ├── Audit-Logs-Role-Management.csv
│   └── NIST-Compliance-Mapping.md
└── LICENSE
```

## 🔐 Key Design Decisions

### 1. Attribute-Based Identity
Users have **department, job title, location** attributes that drive access decisions. This enables:
- Scalable group membership (could use dynamic rules in production)
- Compliance with NIST AC-2 (account management)
- Clear audit trail of role-to-attribute mapping

### 2. Department-Based Groups
Groups map 1:1 to departments:
- `SG-Finance-AllEmployees` → 15 users → Reader on Finance resources
- `SG-IT-AllEmployees` → 22 users → Contributor on IT resources
- Enforces **separation of duties** (NIST AC-5)

### 3. Scope Hierarchy
```
Subscription (Reader: All employees can view)
├─ rg-finance-prod-eus (Reader: Finance only)
├─ rg-it-dev-eus (Contributor: IT only)
└─ rg-production-prod-eus (Reader: Production only)
```

Each scope level grants **minimum necessary privileges** (NIST AC-6).

### 4. Custom Roles
Built-in roles are too broad. Custom roles provide granularity:
- **Role-IT-VMOperator**: Can start/stop/create VMs, **cannot delete**
- Prevents accidental resource destruction
- Enforces **least privilege** principle

### 5. Complete Audit Trail
Every action logged:
- User creation: timestamp, creator, status
- Group changes: what, when, by whom
- Role assignments: which group, which role, which scope
- **Evidence for compliance audits** (NIST AU-2)

## 📊 NIST SP 800-53 Compliance

This design aligns with NIST controls:

| Control | Implementation | Evidence |
|---|---|---|
| **AC-2: Account Management** | 100 user accounts with lifecycle management | Audit logs: user creation, deletion, modification |
| **AC-3: Access Enforcement** | RBAC at subscription/RG/resource level | Role assignments logged with full context |
| **AC-5: Access Restrictions** | Department separation, no role conflicts | Group assignments prevent cross-departmental access |
| **AC-6: Least Privilege** | Custom roles, scope-limited permissions | Role-IT-VMOperator excludes delete operations |
| **AU-2: Audit Logging** | All identity events logged | CSV exports of user, group, and role changes |

## 🚀 How to Replicate This

### Prerequisites
- Azure subscription (free tier works)
- Microsoft Entra ID access
- 15-20 hours of hands-on time

### Steps
1. **Import 100 users** from CSV bulk import
2. **Create 5 department groups** (static or dynamic)
3. **Create 3 resource groups** (Finance, IT, Production)
4. **Assign RBAC roles** to groups on resource groups
5. **Create custom role** with granular permissions
6. **Export audit logs** for compliance evidence
7. **Document everything** in markdown and diagrams

### Full Walkthrough
See `/Documentation` folder for step-by-step implementation guides.

## 💡 Key Learnings

### What This Demonstrates
✅ **Enterprise identity design** — not just "create users"  
✅ **Scalable access model** — groups instead of per-user assignments  
✅ **Security principles** — least privilege, separation of duties  
✅ **Compliance thinking** — every decision tied to NIST controls  
✅ **Audit culture** — logs as evidence, not afterthought  

### Challenges & Solutions
| Challenge | Solution |
|---|---|
| Dynamic group rules unavailable on free tier | Use static groups with clear naming convention |
| PIM & Conditional Access require P2 license | Document concepts; these are enterprise features |
| Manual role assignment doesn't scale | PowerShell scripting included for automation |
| Audit logs hard to interpret | CSV exports + compliance mapping document |

## 📝 Use Cases

### Scenario 1: New Finance Hire
1. Create user account (john.smith@company.com)
2. Set department = "Finance"
3. User automatically appears in SG-Finance-AllEmployees (if dynamic)
4. User gains Reader access to Finance resources
5. Audit log shows: user created, group assignment, access granted
✅ **Zero manual access provisioning**

### Scenario 2: Security Audit
1. Auditor asks: "Who can access Finance resources?"
2. Answer from audit logs: SG-Finance-AllEmployees has Reader role
3. Auditor asks: "Who's in that group?"
4. Answer from logs: 15 Finance employees (listed by name)
5. Auditor asks: "Has this changed?"
6. Answer from logs: Group membership unchanged for 30 days
✅ **Complete compliance evidence in minutes**

### Scenario 3: IT Staff Troubleshooting
1. Developer needs to create test VM
2. They request access from manager
3. Manager approves in PIM (in production)
4. Developer gets temporary Contributor role (2 hours)
5. Developer creates VM, tests, role expires
6. Audit log shows: who, when, duration, approval chain
✅ **Auditable, time-limited privilege elevation**

## 🛠️ Technologies Used

- **Microsoft Entra ID** — Identity provider
- **Azure Portal** — IAM management interface
- **Azure RBAC** — Role-based access control
- **Audit Logs** — Compliance evidence

## 📚 Resources

- [NIST SP 800-53 — Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
- [Microsoft Entra ID Best Practices](https://learn.microsoft.com/en-us/entra/identity/hybrid/whatis-hybrid-identity)
- [Azure RBAC Documentation](https://learn.microsoft.com/en-us/azure/role-based-access-control/)

## 📄 License

MIT License — feel free to use as a template for your own organizations.

## 👤 Author

Built as a comprehensive masterclass in enterprise IAM design.  
Demonstrates practical application of Zero Trust principles and NIST compliance.

---

**Questions?** Open an issue or review the `/Documentation` folder for detailed explanations.
