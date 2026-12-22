# User Permissions and Access Control

## 1. Purpose

This document explains how systems administrators control access to company systems, files and resources.

## 2. Access Control Principles

- **Least Privilege:** Users receive only the permissions needed for their jobs.
- **Role-Based Access Control (RBAC):** Permissions are assigned according to job roles.
- **Separation of Duties:** Sensitive responsibilities are divided where appropriate.
- **Accountability:** User actions should be traceable through approved logging.

## 3. Sample Access Control Matrix

| Role | Read Files | Edit Files | Install Software | Manage Users |
|---|---|---|---|---|
| Employee | Yes | Own files | No | No |
| Manager | Yes | Department files | No | No |
| IT Support | Approved access | Approved access | Authorised tasks | Limited |
| System Administrator | Yes | Yes | Yes | Yes |

*This is a fictional example. Actual permissions depend on company policy.*

## 4. Permission Management Procedure

1. Receive an approved access request.
2. Verify the employee and their role.
3. Identify the resources required.
4. Assign the minimum necessary permissions.
5. Test the access.
6. Record the change.
7. Review permissions regularly.

## 5. Security Risks

- Excessive user privileges.
- Shared accounts.
- Unauthorised software installation.
- Former employees retaining access.
- Weak password practices.

## 6. Recommended Security Measures

- Use individual user accounts.
- Apply least-privilege access.
- Require multi-factor authentication where available.
- Review administrator accounts.
- Remove access when no longer required.
- Maintain access-change records.

## 7. Conclusion

Proper access control reduces security risks and protects organisational information.

*Note: This is a simulated access-control exercise, not permissions configured on a real company network.*
