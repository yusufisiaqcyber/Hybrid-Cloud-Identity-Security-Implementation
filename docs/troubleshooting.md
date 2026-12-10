# Troubleshooting Documentation

## Purpose

This document records implementation issues encountered while building the hybrid identity and cloud access environment. Each record captures the affected component, observed behaviour, root cause, remediation, validation steps, and supporting evidence.

---

## 1. KDS Root Key Creation Failure During Entra Provisioning Agent Setup

**Issue**

During Microsoft Entra Cloud Sync Provisioning Agent configuration, automatic Group Managed Service Account (gMSA) creation failed with the message:

> Unable to create gMSA because KDS may not be running on the domain controller.

Attempting to manually generate the Key Distribution Services (KDS) root key with `Add-KdsRootKey` subsequently failed with a `FileLoadException`: the process could not access the file because it was being used by another process (`HRESULT: 0x80070020`).

**Component**

- Active Directory Domain Services (AD DS)
- Key Distribution Services (`kdssvc`)
- Microsoft Entra Provisioning Agent
- Windows Server 2025 Standard Evaluation (Build 26100)

**Root Cause**

1. **Misplaced domain controller computer object:** `Get-ADDomainController` showed that the domain controller (`SERVER`) was located in the default `CN=Computers` container (`CN=SERVER,CN=Computers,DC=cybernuggetz,DC=iam`) rather than the `OU=Domain Controllers` organizational unit. This prevented the expected domain controller Group Policy and KDS permission application.
2. **Default KDS activation delay:** A newly provisioned Active Directory domain does not have a KDS root key by default. A newly generated key normally requires a 10-hour replication window before becoming active unless its effective time is backdated.

**Resolution**

1. Moved the domain controller computer object from `CN=Computers` to `OU=Domain Controllers`.
2. Forced a Group Policy refresh and restarted the Key Distribution Service:

   ```powershell
   gpupdate /force
   Restart-Service kdssvc -Force
   ```

3. Generated a backdated KDS root key so it would be immediately active for gMSA password generation:

   ```powershell
   Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))
   ```

4. Re-ran the Microsoft Entra Provisioning Agent Configuration wizard to complete creation of `cybernuggetz.iam\\provAgentgMSA`.

**Validation**

- Ran `Get-ADDomainController` and verified that `ComputerObjectDN` resolved to `CN=SERVER,OU=Domain Controllers,DC=cybernuggetz,DC=iam`.
- Ran `Get-KdsRootKey` and confirmed that the KDS root key GUID and backdated effective timestamp were registered in Active Directory.
- Verified that the Microsoft Entra Provisioning Agent wizard completed without error and registered the agent in the Entra tenant.

**Evidence**

```powershell
Get-ADDomainController | Select-Object Name, ComputerObjectDN
```

Expected result:

```text
Name    ComputerObjectDN
SERVER  CN=SERVER,OU=Domain Controllers,DC=cybernuggetz,DC=iam
```

```powershell
Get-KdsRootKey
```

The command returned the registered KDS root key with an effective time backdated by 10 hours.

---


## 2. SAML Sign-In Fails with AADSTS50105

**Issue**

After user assignment, SAML sign-in failed with `AADSTS50105` (application not assigned).

**Component**

- Microsoft Entra ID
- AWS IAM Identity Center
- SAML single sign-on

**Root Cause**

The user had not been assigned to the AWS IAM Identity Center enterprise application in Entra ID. In the Free-tier configuration described in this project, user assignment had to be performed manually. A stale AWS portal browser session could also make it appear that a removed user still had access.

**Resolution**

1. Opened the Entra ID enterprise application and checked **Users and groups** to confirm that the user was in the assignment list.
2. Where group assignment was unavailable because of the tier limitation, assigned the user individually.
3. Cleared the browser session or tested sign-in in an incognito/private browser window.

**Validation**

The user accessed the AWS access portal URL, completed Entra ID authentication, and could see the assigned AWS account and permission set.

**Evidence to Retain**

- Entra ID enterprise application assignment list screenshot. | evidence
- Entra ID sign-in log filtered by user and application. | evidence
- Successful AWS access portal sign-in screenshot. | evidence

---

## 3. Nested Group Members Not Synchronized to AWS

**Issue**

Nested group members were not synchronized to AWS, resulting in users not receiving the expected permission sets.

**Component**

- Microsoft Entra ID SCIM provisioning
- Group membership expansion
- AWS IAM Identity Center

**Root Cause**

The provisioning behaviour recorded during implementation did not recursively expand nested groups. Only members directly belonging to explicitly assigned groups were provisioned.

**Resolution**

1. Checked whether the affected user was a direct member of the assigned group or a member of a subgroup.
2. Where nested membership was unsuitable, flattened the relevant membership structure by adding the user directly to the assigned group.
3. Considered AWS IAM Identity Center's configurable AD Sync as an alternative integration path for AD group synchronization.

**Validation**

Confirmed in AWS IAM Identity Center that the user existed and that the synchronized group membership matched the user's direct membership in Entra ID.

**Evidence to Retain**

- Entra ID group member list showing the user's direct membership. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20group%20member%20list%20showing%20the%20user's%20direct%20membership.png)
- AWS IAM Identity Center user details showing group membership. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/AWS%20IAM%20Identity%20Center%20user%20details%20showing%20group%20membership.png)
- Entra ID provisioning log showing group synchronization records. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20provisioning%20log%20showing%20group%20synchronization%20records.png)

**Implementation Note**

The original architecture had a group-automation constraint associated with the Entra ID Free-tier configuration. Where group assignment cannot be automated through the selected licensing tier, user assignments and AWS access bindings require a controlled reconciliation process. The project documented this as an operational limitation and evaluate a licensing upgrade or an alternative group synchronization method as the environment grows.

---

## 4. AD-Synchronized Security Groups Not Created in AWS IAM Identity Center

**Issue**

User provisioning from Microsoft Entra ID to AWS IAM Identity Center succeeded, but AD-synchronized security groups were not being created in AWS IAM Identity Center. Although users appeared in AWS after SCIM provisioning, their AWS user profiles displayed `Groups (0)`.

**Component**

- On-premises Active Directory Domain Services (AD DS)
- Microsoft Entra Connect
- Microsoft Entra ID
- AWS IAM Identity Center
- SCIM 2.0 provisioning
- Entra enterprise application for AWS IAM Identity Center

**Root Cause**

The initial investigation identified an unsuitable group attribute scoping filter in the Entra enterprise application provisioning configuration.

The existing filter was:

```text
groupTypes EQUALS Security
```

This was unsuitable because `groupTypes` is a multi-valued attribute and was not supported for the scoping-filter approach used in this configuration.

Filtering groups by display name was also unsuitable for the existing directory structure. The AD groups followed established organizational naming conventions rather than AWS-specific naming conventions. Examples included:

- `CNZ-Sales-Employees`
- `HR-Manager`
- `IT-Manager`
- `Logistics-Manager`
- `Sales-Manager`

Renaming these groups solely to accommodate AWS provisioning would have introduced unnecessary changes to the directory.

**Resolution**
The attribute filter was modified.

The new marker value was:

```text
groupTypes EQUALS True
```

This approach preserved existing AD group names and membership structures while providing explicit control over which groups were eligible for AWS provisioning.

**Validation Checklist**

- [ ] Confirmed that the AD group was set to Security.
- [ ] Confirmed that the group attribute synchronized into Microsoft Entra ID.
- [ ] Confirmed that the Entra group scoping filter identified the intended group.
- [ ] Verified that the group was provisioned into AWS IAM Identity Center.
- [ ] Verified that the group's members were synchronized.
- [ ] Confirmed that AWS IAM Identity Center displayed the expected group membership under the affected user.
- [ ] Tested adding and removing a user from the AD group and checked whether the changes propagated to AWS.
- [ ] Confirmed that groups with not being Security were excluded from the intended provisioning scope.

**Validation Status**

The project is reported as completed. Retain the corresponding end-to-end screenshots and provisioning logs as evidence that the description-based scoping configuration and group provisioning were validated in the final environment.

**Evidence Register**

| Evidence ID | Description | Evidence
|---|---|---|
| EV-01 | Entra ID provisioning overview showing successful initial user synchronization. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20provisioning%20overview%20showing%20successful%20initial%20user%20synchronization..png) |
| EV-02 | Entra ID group scoping filter showing the original `groupTypes EQUALS Security` configuration. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20group%20scoping%20filter%20showing%20the%20original%20groupTypes%20EQUALS%20Security%20configuration.png) |
| EV-03 | Entra ID All Groups page showing existing AD-synchronized security groups and their organizational naming conventions. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20All%20Groups%20page%20showing%20existing%20AD-synchronized%20security%20groups%20and%20their%20organizational%20naming%20conventions.png) |
| EV-04 | AWS IAM Identity Center user profile showing a successfully SCIM-created user with `Groups (0)`. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/AWS%20IAM%20Identity%20Center%20user%20profile%20showing%20a%20successfully%20SCIM-created%20user%20with%20Groups%20(0).png) |
| EV-05 | Entra ID group properties confirming synchronization of the group attribute. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20ID%20group%20properties%20confirming%20synchronization%20of%20the%20group%20attribute.png) |
| EV-06 | AWS IAM Identity Center Groups page showing successfully provisioned groups. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/AWS%20IAM%20Identity%20Center%20Groups%20page%20showing%20successfully%20provisioned%20groups.png) |
| EV-07 | AWS IAM Identity Center user profile showing the expected group membership. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/AWS%20IAM%20Identity%20Center%20user%20profile%20showing%20the%20expected%20group%20membership.png) |
| EV-8 | Entra provisioning logs showing successful group and membership provisioning operations. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Entra%20provisioning%20logs%20showing%20successful%20group%20and%20membership%20provisioning%20operations.png) |

EV-01 to EV-04 document the initial state and troubleshooting. EV-05 to EV-8 document the remediation and final validation.

---

## 5. S3 Access Denied When Uploading to the Payroll Prefix

**Issue**

A federated user received an **Access denied** error when attempting to upload `jwt-handbook-v0_14_2.pdf` to:

```text
s3://241904577109-account-dept-bucket/payroll/
```

The user was assuming the `AccountsPayrollPermissionSet` role.

**Component**

- Amazon S3
- AWS IAM
- AWS IAM Identity Center
- AWS account: `241904577109`
- S3 bucket and prefix: `241904577109-account-dept-bucket/payroll/`
- Permission set: `AccountsPayrollPermissionSet`
- IAM policy: `AccountsPayrollGroupPolicy`

**Root Cause**

1. **S3 resource ARN case mismatch:** S3 object prefixes and IAM policy resource ARNs are case-sensitive. The target prefix was lowercase (`payroll/`), but `AccountsPayrollGroupPolicy` granted `s3:PutObject` access to an uppercase prefix:

   ```text
   arn:aws:s3:::241904577109-account-dept-bucket/Payroll/*
   ```

2. **Permission set not provisioned during an earlier attempt:** Earlier testing with `AccountsEmployeePermission` also failed because the permission set was in a **Not provisioned** state in IAM Identity Center. The policy update had therefore not propagated to the target AWS account.

**Resolution**

1. Opened **IAM Console → Policies → AccountsPayrollGroupPolicy → Edit policy**.
2. Updated the JSON policy resource ARN from the uppercase `Payroll` prefix to the lowercase `payroll` prefix:

   ```text
   arn:aws:s3:::241904577109-account-dept-bucket/payroll/*
   ```

3. Saved the updated policy version.
4. Verified that `AccountsPayrollPermissionSet` had the updated policy attached and was provisioned to AWS account `241904577109`.

**Validation**

1. Signed in to the AWS access portal as the federated Entra ID user and assumed `AccountsPayrollPermissionSet`.
2. Navigated to the `payroll/` prefix and uploaded `jwt-handbook-v0_14_2.pdf` successfully.
3. Performed a negative-access test and confirmed that the user could not upload or delete objects outside the `payroll/` prefix, such as within `Expenditure/`.

**Evidence**

- **S3 console upload logs:** Initial failed upload showing `Access denied` for the `payroll/` destination.  | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/Access%20denied%20firing.png)
- **IAM policy definition:** `AccountsPayrollGroupPolicy` policy version history showing the resource ARN corrected from `Payroll/*` to `payroll/*`. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/payroll%20policy.png)
- **AWS CloudTrail:** `PutObject` event showing successful authorization for the assumed role `AWSReservedSSO_AccountsPayrollPermissionSet_*`. | [evidence](https://github.com/yusufisiaqcyber/Hybrid-Cloud-Identity-Security-Implementation/blob/main/screnshoots/cloud%20trail%20assume%20role.png)

---

## Operational Lessons

- Verify domain controller placement and directory service prerequisites before configuring provisioning agents.
- Treat SAML authentication and SCIM provisioning as separate functions; success in one does not prove success in the other.
- Validate source attributes and SCIM mappings before troubleshooting downstream authorization.
- Do not assume nested group membership will be expanded by the provisioning service.
- Use explicit, controlled scoping to limit which directory groups are provisioned to cloud services.
- Check exact resource ARN paths, including case, when troubleshooting AWS policy decisions.
- Confirm that permission sets and policy changes are provisioned to the target AWS account.
- Retain both positive and negative authorization evidence. A successful allowed action alone does not demonstrate least privilege.
