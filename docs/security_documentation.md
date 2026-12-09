# Security Documentation

## 1. Purpose and Security Objectives

This document records the principal threats identified in the hybrid identity and cloud access implementation, together with the controls selected to reduce those risks.

The primary security objective is to maintain:

- **Active Directory Domain Services (AD DS)** as the authoritative source for workforce identities and group memberships.
- **Microsoft Entra ID** as the synchronization and federation intermediary.
- **AWS IAM Identity Center** as the destination for centrally provisioned identities and AWS access assignments.

Group provisioning is controlled through an explicit `AWS-SCIM` marker in the AD group `description` attribute. This identifies groups approved for AWS provisioning without requiring changes to existing organizational group names or structures.

---

## 2. Hybrid Identity Synchronization: Threats and Mitigations

| Threat | Mitigation |
|---|---|
| Agent service account credential leakage | Use a Group Managed Service Account (gMSA) with automatic password rotation. |
| Synchronization channel eavesdropping | Enforce TLS 1.2 for synchronization communications. |
| Excessive permissions assigned to the synchronization agent | Grant the agent only the minimum permissions required to read from and write to the specified OUs. Do not retain Domain Admin privileges beyond the installation phase. |
| Synchronization service account used for interactive login | Prohibit synchronization service accounts from interactive console login. |
| Excessive directory objects or attributes synchronized | Synchronize only necessary OUs and attributes. Use OU scoping to reduce the exposure surface. |
| Unauthorized changes to cloud identity configuration | Restrict the Hybrid Identity Administrator role and enable audit logging. |
| Synchronization service account cannot be changed after installation | Account for the distinction documented during implementation: the Connect Sync service account cannot be changed after installation, while the Cloud Sync agent account can be reconfigured. Apply the appropriate account design before deployment. |

---

## 3. Entra ID to AWS SCIM Provisioning: Threats and Mitigations

| Threat | Mitigation |
|---|---|
| SCIM bearer token leakage, allowing unauthorized creation or modification of users and groups in AWS IAM Identity Center | Store the token in a password manager or AWS Secrets Manager. Do not hardcode it in code or documentation. Rotate the SCIM token before expiry; the project notes that AWS sends reminders beginning 90 days before expiration. |
| Entra ID Free-tier assignment limitations cause permission drift, potentially leaving departed employees with AWS access | Establish a periodic manual reconciliation process. Compare the Entra ID assigned-user list with the AWS IAM Identity Center user list monthly and remove users who are no longer assigned. Document the control gap and evaluate an Entra ID P1 upgrade for group automation. |
| Compromise of the Entra ID identity source compromises the AWS trust chain | Enforce MFA through Entra ID. Use Conditional Access where licensing permits; otherwise enforce MFA for all users. Strictly control Entra ID Global Administrator and Hybrid Identity Administrator roles. |
| SCIM-provisioned user sessions remain valid after deprovisioning | Account for the session persistence behaviour documented during implementation: disabling a user blocks new logins, but existing sessions may remain valid for up to 12 hours. For high-risk personnel, perform AWS session revocation as an additional response action. |
| Missing or duplicate user attributes cause SCIM synchronization failures | Ensure synchronized users have `firstName`, `lastName`, `displayName`, and `userName`. Avoid unsupported multi-value attributes, such as multiple phone numbers or email values. |
| Nested group members are not synchronized and therefore do not receive expected AWS permissions | Use direct group membership for identities requiring AWS access. Do not assume that Entra ID SCIM recursively expands nested groups. |
| `AdministratorAccess` is assigned too broadly | Apply least privilege when assigning permission sets. Limit management-account access to a very small number of administrators and use the shortest practical session duration, such as one hour. |
| Attribute deletion is not synchronized, potentially leaving residual AWS attributes or access state | Treat attribute clearing as an operational control requiring verification. Where clearing an Entra ID attribute does not remove its AWS counterpart, perform and record the required manual remediation. |

---

## 4. Group Provisioning and Scope Protection

| Threat | Mitigation |
|---|---|
| Unauthorized group provisioning | Use attribute-based group scoping through the AD group `description` attribute. Only groups explicitly marked `AWS-SCIM` are eligible for the intended AWS provisioning scope. |
| Unauthorized modification of provisioning scope | Restrict permissions to modify AD security groups and their attributes to authorized administrators. Changes to the `AWS-SCIM` marker must follow administrative approval procedures. |
| Privilege escalation through group membership manipulation | Restrict membership management of privileged AD groups to authorized personnel. Review membership changes and verify that AWS permission sets reflect approved business responsibilities. |
| Exposure of unnecessary directory information | Use provisioning filters to limit the groups and users synchronized to AWS IAM Identity Center. Exclude unrelated infrastructure and administrative groups. |
| Identity and group synchronization failure | Monitor Entra provisioning logs and AWS IAM Identity Center for synchronization failures, unexpected deletions, and membership inconsistencies. |
| Nested group membership inconsistencies | Use direct group membership for identities requiring AWS access. Validate actual synchronized membership rather than assuming nested memberships are recursively provisioned. |

---

## 5. AWS Account and Data Access: Threats and Mitigations

| Threat | Mitigation |
|---|---|
| Unauthorized AWS account access | Assign AWS permission sets to approved groups where the selected licensing and provisioning model supports group-based assignment. Apply least-privilege permissions within each permission set. |
| Unauthorized access following employee termination | Ensure account disablement and group membership removal in AD propagate through Entra Connect and SCIM to AWS IAM Identity Center. Validate deprovisioning behaviour and reconcile manually where automation is constrained. |
| Unauthorized cross-department data access or privilege escalation | Enforce least-privilege S3 prefix isolation through IAM customer-managed policies. For example, `AccountsPayrollGroupPolicy` restricts `s3:GetObject`, `s3:PutObject`, and `s3:DeleteObject` to the designated payroll prefix: `arn:aws:s3:::241904577109-account-dept-bucket/payroll/*`. |
| Stale identities and excessive standing privileges | Use federated authentication through Microsoft Entra ID and AWS IAM Identity Center rather than static IAM users with long-lived access keys. Use short-lived temporary session credentials and bind permissions to approved identity groups through permission sets. |
| Policy changes are not applied to the target AWS account | Use customer-managed policies referenced by permission sets and explicitly verify that the permission set is in the **Provisioned** state for the target AWS account. Do not assume that editing a policy alone updates the effective account permissions. |
| Misconfiguration of federation and provisioning | Maintain separate validation procedures for SAML authentication and SCIM provisioning. Successful authentication must not be treated as evidence of successful identity or group provisioning. |

---

## 6. Access Control Design

### 6.1 Identity and Group Authority

Active Directory is the authoritative source for workforce identities and group memberships. Microsoft Entra Connect synchronizes the relevant directory objects to Entra ID. The `AWS-SCIM` description marker identifies the AD groups intended for provisioning to AWS.

### 6.2 Federation and AWS Access

Microsoft Entra ID provides the federated authentication path to AWS IAM Identity Center through SAML. SCIM is used separately to provision users and groups. AWS permission sets define the permissions available when users access assigned AWS accounts.

### 6.3 Department-Level S3 Isolation

Departmental access is constrained at the S3 object-prefix level through IAM policy resource ARNs. The payroll policy, for example, is scoped to:

```text
arn:aws:s3:::241904577109-account-dept-bucket/payroll/*
```

The resource path must match the actual S3 prefix, including letter casing. Access testing should include both permitted and prohibited actions to demonstrate that the boundary is effective.

### 6.4 Permission Set Deployment

Permission set policy changes must be followed by provisioning verification. The target AWS account must show the permission set as **Provisioned** before the change is treated as deployed and effective.

---

## 7. Operational Security Requirements

The following activities should be part of ongoing administration:

1. Review Entra ID provisioning logs for failed, skipped, or unexpected provisioning operations.
2. Reconcile Entra ID assignments, AWS IAM Identity Center users, group memberships, and permission-set assignments on a defined schedule.
3. Review membership changes to privileged AD groups and groups marked `AWS-SCIM`.
4. Protect and rotate the SCIM bearer token; never include it in source control or project documentation.
5. Review Entra ID privileged role assignments and enforce MFA for administrators and users.
6. Validate joiner, mover, and leaver changes across AD, Entra ID, and AWS.
7. Test S3 access boundaries using both allowed and denied operations.
8. Verify permission set provisioning after policy changes.
9. Retain audit logs and screenshots that demonstrate both configuration and effective access behaviour.

---

## 8. Known Constraints and Control Gaps

The implementation records the following constraints:

- The Entra ID Free-tier configuration used in the project limits group assignment capabilities for the AWS enterprise application. Where group-based assignment is unavailable, manual assignment and reconciliation are required.
- The provisioning behaviour used in the project does not recursively expand nested group memberships. Users requiring AWS access must be direct members of the relevant provisioned group.
- Clearing an attribute in Entra ID may not remove the corresponding attribute in AWS; verify and remediate such cases manually.
- Disabling a user may not immediately invalidate already-established AWS sessions. For high-risk offboarding events, revoke sessions through the relevant AWS controls as well.
- Permission set policy changes must be provisioned to the target AWS account before the updated permissions are considered active.

These constraints should be treated as documented operational considerations, not as reasons to weaken the intended access controls.

---

## 9. Security Validation Evidence

Retain evidence that demonstrates the controls are configured and operating as intended. Useful evidence includes:

- AD group properties showing the `AWS-SCIM` marker.
- Entra ID group properties showing that the marker synchronized successfully.
- Entra provisioning scope and attribute mapping configuration.
- Entra provisioning logs showing successful and failed provisioning events.
- AWS IAM Identity Center users and groups showing expected SCIM-provisioned objects and memberships.
- SAML sign-in evidence and AWS access portal assignment evidence.
- Permission set configuration and **Provisioned** status.
- Customer-managed IAM policy JSON showing the intended S3 resource prefix.
- Successful S3 upload or read test within the permitted prefix.
- Denied access test outside the permitted prefix.
- CloudTrail events supporting the relevant authorization and administrative changes.

**Credential handling:** Do not include SCIM bearer tokens, passwords, private keys, recovery codes, or other secrets in screenshots, Markdown files, Git history, or other portfolio evidence.
