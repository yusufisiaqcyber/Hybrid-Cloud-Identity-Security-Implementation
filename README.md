# Hybrid Cloud Identity Security Implementation

A hybrid identity and access management implementation that connects an on-premises Active Directory environment to Microsoft Entra ID, federates Entra ID authentication to AWS IAM Identity Center, provisions identities through SCIM, and applies AWS access through permission sets and least-privilege IAM policies.

> **Project status:** Completed  
> **Scope:** Active Directory, Microsoft Entra ID, SAML 2.0, SCIM, AWS IAM Identity Center, AWS permission sets, and customer-managed IAM policies.  
> **Out of scope:** GitHub Actions/workload identity federation and Terraform. These are intentionally reserved for a separate project.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Objectives](#2-objectives)
- [3. Architecture](#3-architecture)
- [4. Technology Stack](#4-technology-stack)
- [5. Identity and Access Design](#5-identity-and-access-design)
- [6. Repository Structure](#6-repository-structure)
- [7. Implementation Walkthrough](#7-implementation-walkthrough)
  - [Phase 1: Active Directory foundation](#phase-1-active-directory-foundation)
  - [Phase 2: Entra Cloud Sync](#phase-2-microsoft-entra-cloud-sync)
  - [Phase 3: SAML federation](#phase-3-saml-federation-between-entra-id-and-aws)
  - [Phase 4: SCIM provisioning](#phase-4-scim-provisioning-from-entra-id-to-aws)
  - [Phase 5: AWS permission sets and policies](#phase-5-aws-permission-sets-and-policies)
- [8. Access Control Model](#8-access-control-model)
- [9. Validation and Testing](#9-validation-and-testing)
- [10. Security Considerations](#10-security-considerations)
- [11. Troubleshooting](#11-troubleshooting)
- [12. Known Constraints and Design Decisions](#12-known-constraints-and-design-decisions)
- [13. Evidence and Screenshots](#13-evidence-and-screenshots)
- [14. Reproduction Notes](#14-reproduction-notes)
- [15. Future Enhancements](#15-future-enhancements)
- [16. Author](#16-author)

---

## 1. Project Overview

Organizations commonly operate identities across on-premises infrastructure and cloud platforms. Without a coordinated identity architecture, user accounts and permissions can become fragmented, difficult to govern, and vulnerable to excessive access.

This project demonstrates a hybrid identity architecture in which:

1. **Active Directory (AD)** acts as the on-premises identity source.
2. **Microsoft Entra Cloud Sync** synchronizes selected AD identities and groups to Microsoft Entra ID.
3. **Microsoft Entra ID** acts as the cloud identity provider (IdP).
4. **SAML 2.0 federation** enables users to authenticate to AWS IAM Identity Center using their Entra identities.
5. **SCIM provisioning** automates the creation and maintenance of users and groups in AWS IAM Identity Center.
6. **AWS IAM Identity Center permission sets** provide account-level access.
7. **Customer-managed IAM policies** define more specific permissions, including department-oriented access to S3 resources.

The implementation separates authentication from provisioning and authorization:

- **SAML** establishes the federated authentication relationship.
- **SCIM** synchronizes identity objects.
- **Permission sets and IAM policies** determine what provisioned identities can access in AWS.

This separation is central to the design: successful sign-in does not automatically grant broad AWS permissions, and provisioning an identity does not by itself determine what that identity is authorized to do.

## 2. Objectives

The project was built to demonstrate the following capabilities:

- Establish an on-premises Active Directory identity environment.
- Synchronize AD users and security groups to Microsoft Entra ID using Cloud Sync.
- Configure Microsoft Entra ID as the external identity provider for AWS IAM Identity Center.
- Configure SAML-based single sign-on between Entra ID and AWS.
- Configure automated SCIM provisioning from Entra ID to AWS IAM Identity Center.
- Apply provisioning scope so that only intended identities are synchronized.
- Assign AWS permission sets to users and groups.
- Create and attach customer-managed IAM policies to permission sets.
- Apply least-privilege access to department-specific AWS resources.
- Validate both permitted and denied access paths.

## 3. Architecture

### 3.1 Logical architecture

```mermaid
flowchart TB
    subgraph ONPREM["On-premises environment"]
        AD["Active Directory Domain Services<br/>Users · Groups · OUs"]
        AGENT["Microsoft Entra Cloud Sync agent<br/>gMSA"]
        AD --> AGENT
    end

    subgraph ENTRA["Microsoft Entra ID"]
        CLOUD["Cloud directory<br/>Synchronized users and groups"]
        SAML["Enterprise application<br/>AWS IAM Identity Center<br/>SAML 2.0"]
        SCIM["Provisioning service<br/>SCIM 2.0"]
        AGENT -->|"Directory synchronization"| CLOUD
        CLOUD --> SAML
        CLOUD --> SCIM
    end

    subgraph AWS["AWS Cloud"]
        IDC["AWS IAM Identity Center<br/>External identity provider"]
        USERS["AWS Identity Center users<br/>and groups"]
        PS["Permission sets"]
        IAM["AWS IAM roles and policies"]
        RES["AWS resources<br/>including department S3 prefixes"]
        IDC --> USERS
        USERS --> PS
        PS --> IAM
        IAM --> RES
    end

    SAML -->|"Federated authentication"| IDC
    SCIM -->|"User and group provisioning"| USERS
```

### 3.2 Authentication flow

```mermaid
sequenceDiagram
    actor User
    participant Entra as Microsoft Entra ID
    participant AWS as AWS IAM Identity Center
    participant Account as AWS account

    User->>AWS: Open AWS access portal
    AWS->>Entra: Redirect for SAML authentication
    Entra->>User: Authenticate user
    User->>Entra: Complete authentication and MFA as configured
    Entra-->>AWS: Return signed SAML assertion
    AWS->>AWS: Validate assertion and identify user
    AWS-->>User: Display assigned AWS accounts and roles
    User->>Account: Select account and permission set
    Account-->>User: Grant session with mapped role permissions
```

### 3.3 Provisioning flow

```mermaid
flowchart LR
    AD["Active Directory"] -->|"Cloud Sync"| ENTRA["Microsoft Entra ID"]
    ENTRA -->|"SCIM 2.0<br/>scoped provisioning"| AWSIDC["AWS IAM Identity Center"]
    AWSIDC --> U["Users"]
    AWSIDC --> G["Groups"]
    U --> A["Account assignments"]
    G --> A
    A --> P["Permission sets"]
    P --> R["AWS IAM roles"]
```

**Important distinction:** The SAML path handles authentication. The SCIM path handles identity provisioning. AWS authorization is applied through account assignments and permission sets.

## 4. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| On-premises directory | Microsoft Active Directory Domain Services | Source of users, groups, and organizational identity data |
| Directory synchronization | Microsoft Entra Cloud Sync | Synchronizes selected on-premises identities to Entra ID |
| Cloud identity provider | Microsoft Entra ID | Cloud identity directory and SAML identity provider |
| Federation protocol | SAML 2.0 | Federated authentication between Entra ID and AWS IAM Identity Center |
| Provisioning protocol | SCIM 2.0 | Automated user and group provisioning to AWS |
| AWS identity service | AWS IAM Identity Center | Centralized access to AWS accounts |
| Authorization | AWS permission sets | Defines the permissions associated with account access |
| Policy engine | AWS IAM customer-managed policies | Defines resource-level and action-level permissions |
| Resource example | Amazon S3 | Department-specific resource access and isolation |
| Policy format | JSON | Defines AWS IAM policy documents |
| Documentation/evidence | Markdown and screenshots | Records architecture, implementation, policies, and validation |

## 5. Identity and Access Design

### 5.1 Identity lifecycle path

The intended identity path is:

`Active Directory → Microsoft Entra ID → AWS IAM Identity Center`

AD is the authoritative starting point for the identities created in this lab. Cloud Sync makes those identities available in Entra ID. Entra ID then provisions the in-scope identities into AWS IAM Identity Center through SCIM.

### 5.2 Authentication, provisioning, and authorization

| Function | Mechanism | Responsibility |
|---|---|---|
| Directory synchronization | Entra Cloud Sync | Synchronize AD identities to Entra ID |
| Authentication | SAML 2.0 | Establish user sign-in to AWS through Entra ID |
| Provisioning | SCIM 2.0 | Create and maintain users and groups in AWS IAM Identity Center |
| Authorization | Permission sets and IAM policies | Control AWS account, service, action, and resource access |

### 5.3 Group-oriented access

AD security groups are used to represent access populations. Synchronized groups can then be used in AWS IAM Identity Center account assignments, with permission sets determining the access granted.

The repository contains four policy documents:

- `AccountsEmployeeGroupPolicy.json`
- `AccountsPayrollGroupPolicy.json`
- `AccountsExpenditureGroupPolicy.json`
- `AccountsRevenueGroupPolicy.json`

The filenames indicate the intended employee, payroll, expenditure, and revenue policy areas. Review each JSON policy document to confirm its exact actions, resources, and conditions before deploying it.

## 6. Repository Structure

The project directory shown in the implementation environment is organized as follows:

```text
Hybrid cloud Identity Security Implementation/
│
├── README.md
├── LICENSE
│
├── docs/
│   ├── Implementation.md
│   ├── troubleshooting.md
│   └── Security documentation.md
│
├── policies/
│   ├── AccountsEmployeeGroupPolicy.json
│   ├── AccountsPayrollGroupPolicy.json
│   ├── AccountsExpenditureGroupPolicy.json
│   └── AccountsRevenueGroupPolicy.json
│
└── screenshots/
    └── [implementation and validation evidence]
```

### Directory purpose

| Path | Purpose |
|---|---|
| `docs/` | Detailed implementation steps, troubleshooting records, and security documentation |
| `policies/` | AWS IAM customer-managed policy JSON documents |
| `screenshots/` | Evidence of configuration, provisioning, assignments, and access tests |
| `LICENSE` | Repository licensing terms |
| `README.md` | Project overview, architecture, design, and navigation |

## 7. Implementation Walkthrough

The steps below document the implementation sequence recorded for this project. Exact portal labels can change as Microsoft and AWS update their consoles.

### Phase 1: Active Directory foundation

1. Prepare the on-premises Active Directory domain.
2. Create the required Organizational Units (OUs).
3. Create test users and security groups.
4. Organize users and groups according to the access populations required by the project.
5. Record the user principal names (UPNs) and group names that will be used during synchronization and validation.

**Expected outcome:** The on-premises directory contains the users and security groups that will be synchronized to Entra ID.

### Phase 2: Microsoft Entra Cloud Sync

1. In Microsoft Entra ID, create a dedicated synchronization account named `cloudsync-admin`.
2. Assign the **Hybrid Identity Administrator** role to the account.
3. Sign in with the account, complete the initial password change, and configure MFA.
4. Navigate to the Entra Cloud Sync configuration area.
5. Start a new AD-to-Entra ID synchronization configuration.
6. Download the on-premises provisioning agent.
7. Install the agent on the Active Directory server.
8. Authenticate the agent configuration using the dedicated Entra synchronization account.
9. Configure the Group Managed Service Account (gMSA) as prompted by the agent setup.
10. Return to the Entra admin center and confirm that the on-premises agent is listed and active.
11. Confirm that the intended AD users and groups appear in Entra ID.

**Expected outcome:** AD identities and groups are synchronized to the Entra cloud directory.

**Operational note:** The gMSA is a service identity used by the synchronization agent. Do not publish its password, credentials, or other secrets in the repository.

### Phase 3: SAML federation between Entra ID and AWS

#### Configure AWS IAM Identity Center as an Entra enterprise application

1. In the Entra admin center, open **Enterprise applications**.
2. Create a new application and select **AWS IAM Identity Center**.
3. Open the application's **Single sign-on** configuration.
4. Select **SAML**.
5. In AWS IAM Identity Center, open **Settings → Identity source**.
6. Change the identity source to **External identity provider**.
7. Select the appropriate service-provider metadata option and download or obtain the AWS SAML metadata.
8. Upload the AWS service-provider metadata to the Entra SAML configuration so the Identifier and Reply URL can be populated.
9. Download the Entra **Federation Metadata XML**.

#### Configure Entra ID as the AWS identity provider

1. Return to AWS IAM Identity Center's external identity provider configuration.
2. Locate the AWS access portal sign-in URL and configure the corresponding sign-on URL in Entra as required.
3. Upload the Federation Metadata XML downloaded from Entra ID into AWS.
4. Review the SAML configuration on both sides and save the configuration.

#### Validate federation

1. For an initial federation test, assign a test user directly to the AWS IAM Identity Center enterprise application in Entra ID.
2. Open the AWS access portal.
3. Sign in using the assigned Entra user.
4. Confirm that authentication is redirected to Entra ID and that the user can return to the AWS access portal.

**Expected outcome:** Entra ID successfully authenticates a test user to AWS IAM Identity Center through SAML.

### Phase 4: SCIM provisioning from Entra ID to AWS

#### Enable SCIM in AWS

1. In AWS IAM Identity Center, open **Settings → Identity source → Provisioning**.
2. Enable automatic provisioning.
3. Copy the SCIM endpoint URL.
4. Generate or copy the SCIM access token.
5. Store the token securely. Do not commit it to Git or include it in screenshots.

#### Configure automatic provisioning in Entra ID

1. Open the AWS IAM Identity Center enterprise application in Entra ID.
2. Select **Provisioning**.
3. Set the provisioning mode to **Automatic**.
4. Enter the AWS SCIM endpoint in **Tenant URL**.
5. Enter the SCIM access token in **Secret Token**.
6. Select **Test Connection**.
7. Save the configuration after the connection test succeeds.

#### Configure provisioning scope

Due to licensing constraint affecting the ability to assign AD-synchronized groups directly to the AWS enterprise application. The selected approach was to use attribute-based scoping rather than relying exclusively on application assignment.

The recorded configuration was:

- Set the provisioning scope to **Sync all users and groups**.
- Add a user scoping filter using:
  - Attribute: `userPrincipalName`
  - Operator: `ENDS_WITH`
  - Value: the intended Entra tenant UPN suffix
- Add a group scoping filter using:
  - Attribute: `securityEnabled`
  - Operator: `EQUALS`
  - Value: `True`

The UPN suffix in the original lab notes is tenant-specific. Replace it with the actual suffix in the environment being configured.

**Scope warning:** “Sync all users and groups” is broad. The attribute filters are therefore a security boundary, not a cosmetic setting. Confirm that the filters select only the intended identities before enabling ongoing provisioning.
#### Test provisioning

1. Use **Provision on demand** to test an individual user and group.
2. Review the provisioning result and Entra provisioning logs.
3. Confirm that the intended user and group objects appear in AWS IAM Identity Center.
4. Start the provisioning cycle after the on-demand tests succeed.
5. Review subsequent provisioning logs for failures, skipped objects, or unexpected scope.

**Expected outcome:** In-scope users and groups are created and maintained in AWS IAM Identity Center through SCIM.

### Phase 5: AWS permission sets and policies

#### Create permission sets

1. Open AWS IAM Identity Center.
2. Navigate to **Permission sets**.
3. Create a permission set using an AWS-managed predefined policy when the required access matches an available managed policy.
4. Where more precise access is required, create a custom permission set.
5. Configure the relevant session settings and permissions.
6. Create the permission set.

#### Create customer-managed policies

1. Open the AWS IAM console.
2. Navigate to **Policies**.
3. Create a customer-managed policy using the relevant JSON document in the repository's `policies/` directory.
4. Review the policy's allowed actions, resources, and conditions.
5. Create the policy in the target AWS account.
6. Return to IAM Identity Center.
7. Open the relevant permission set.
8. Under **Customer managed policies**, attach the policy by its exact name and path.
9. Save the permission set.

Customer-managed policies referenced by a permission set must exist in the AWS account where that permission set is provisioned. Ensure the policy name and path match what the permission set expects.

#### Assign permission sets to users and groups

1. In IAM Identity Center, open **AWS accounts**.
2. Select the target AWS account.
3. Choose the intended users or groups.
4. Assign the relevant permission set.
5. Submit the assignment.
6. Wait for the permission set to be provisioned to the AWS account.
7. Sign in through the AWS access portal and test the resulting access.

A permission set is the configuration from which IAM Identity Center provisions an IAM role into the target AWS account. A user selects the corresponding account and role in the access portal. Multiple policies can be included in one permission set, but the combined permissions must be reviewed to avoid granting excessive access.

**Expected outcome:** Users and groups receive AWS account access through the permission sets assigned to them.

## 8. Access Control Model

The project uses group-oriented access assignment and permission sets to separate identity populations from AWS permissions.

Conceptually:

```text
AD security group
       |
       v
Microsoft Entra ID synchronized group
       |
       v
AWS IAM Identity Center group
       |
       v
AWS account assignment
       |
       v
Permission set
       |
       v
AWS IAM role + attached policies
       |
       v
Permitted AWS actions on defined resources
```

### Department-oriented policy documents

| Policy document | Intended access area |
|---|---|
| `AccountsEmployeeGroupPolicy.json` | Employee-related access |
| `AccountsPayrollGroupPolicy.json` | Payroll-related access |
| `AccountsExpenditureGroupPolicy.json` | Expenditure-related access |
| `AccountsRevenueGroupPolicy.json` | Revenue-related access |

These descriptions are based on the filenames. The actual authorization granted is determined by each JSON policy's `Effect`, `Action`, `Resource`, and any `Condition` elements.

### Least-privilege principles applied

- Use groups to represent access populations rather than assigning permissions ad hoc to individual users.
- Use permission sets to define the access available in each AWS account.
- Use customer-managed policies when predefined permissions are too broad or do not express the required resource boundary.
- Restrict resource ARNs to the intended resources and paths.
- Validate both allowed and denied operations.
- Avoid attaching broad administrative permissions when a narrower policy can meet the requirement.

## 9. Validation and Testing

A successful configuration should be validated at each layer rather than relying on a single successful sign-in.

| Layer | Validation activity | Expected result |
|---|---|---|
| Active Directory | Confirm test users and security groups exist | Required objects are present |
| Cloud Sync | Review agent health and synchronized objects | Intended users and groups appear in Entra ID |
| SAML federation | Sign in to the AWS access portal with a test Entra user | Authentication completes successfully |
| SCIM connection | Test the SCIM connection in Entra provisioning | Credentials are accepted |
| SCIM user provisioning | Provision a test user on demand | User appears in AWS IAM Identity Center |
| SCIM group provisioning | Provision a test group on demand | Group appears in AWS IAM Identity Center |
| Provisioning scope | Review selected and excluded objects | Only intended identities are provisioned |
| Account assignment | Assign a test group or user to an AWS account | Assignment is created |
| Permission set | Confirm permission set is provisioned | Corresponding role is available in the account |
| Authorization | Test permitted actions | Intended actions succeed |
| Authorization boundary | Test an action outside the policy scope | Access is denied |

### Suggested evidence to retain

- AD OU, user, and group configuration.
- Entra Cloud Sync agent health and synchronization status.
- Entra enterprise application SAML configuration (excluding secrets).
- AWS IAM Identity Center external identity provider configuration.
- Successful AWS access portal sign-in.
- Entra provisioning configuration and provisioning logs.
- AWS IAM Identity Center users and groups after SCIM provisioning.
- Permission set configuration and account assignments.
- Customer-managed policy JSON and policy attachment.
- Positive and negative resource access tests.

Do not include passwords, SCIM tokens, private keys, recovery codes, or other secrets in screenshots or repository files.

## 10. Security Considerations

| Security area | Risk | Control / consideration |
|---|---|---|
| Synchronization identity | Compromise of the account used to configure Cloud Sync | Use a dedicated account, assign only the required administrative role, protect it with MFA, and monitor its use |
| gMSA | Misuse or exposure of the synchronization service identity | Use the managed service account as designed; do not disclose credentials or grant unnecessary privileges |
| Directory synchronization | Unintended users or groups entering the cloud directory | Review synchronization scope and validate synchronized objects |
| SAML federation | Incorrect trust configuration or unauthorized application access | Protect federation metadata, validate the trust configuration, and restrict application access |
| SCIM token | Unauthorized provisioning changes if the token is exposed | Store the token securely, restrict access, and rotate it if exposed |
| SCIM scope | Excessive identity provisioning | Use narrow, tested scoping filters and review provisioning logs |
| Group membership | Incorrect group membership leading to excess AWS access | Review group membership and test the effective access of representative users |
| Permission sets | Excessive AWS permissions | Apply least privilege and avoid broad managed policies unless justified |
| Customer-managed policies | Overly broad actions or resource ARNs | Review policy JSON and test both allowed and denied operations |
| S3 resource isolation | Users accessing another department's data | Scope S3 resource ARNs to the intended bucket and prefix; validate case-sensitive paths |
| Access lifecycle | Stale access after role or group changes | Monitor provisioning and assignment changes; test deprovisioning and access removal |

### Secrets and repository hygiene

The repository should contain configuration examples and policy documents, not credentials. Before publishing:

- Remove SCIM access tokens and any other secrets from documentation and screenshots.
- Do not commit passwords, private keys, certificates containing private key material, or exported browser sessions.
- Review screenshots for tenant IDs, personal information, account details, and sensitive configuration.
- Keep environment-specific values clearly identified as placeholders where they are not intended to be public.
- Review the JSON policies for account-specific ARNs and identifiers before reuse.

## 11. Troubleshooting

Troubleshooting records are maintained separately in `docs/troubleshooting.md`.

Issues documented during the implementation include:

- Cloud Sync agent and gMSA setup problems.
- Users not being provisioned from Entra ID to AWS IAM Identity Center.
- SCIM validation errors caused by attribute mapping or multi-valued attribute handling.
- SAML sign-in errors caused by missing enterprise application assignment.
- Nested group membership not synchronizing as expected.
- AD-synchronized groups not being provisioned to AWS.
- S3 `AccessDenied` errors caused by resource ARN and prefix mismatches.

When diagnosing a failure, identify which layer is failing:

1. **Synchronization:** Is the object present in Entra ID?
2. **Federation:** Can the user authenticate to the AWS access portal?
3. **Provisioning:** Does the object appear in AWS IAM Identity Center?
4. **Assignment:** Is the user or group assigned to the AWS account and permission set?
5. **Authorization:** Does the resulting IAM role allow the requested action on the target resource?

This avoids treating authentication, provisioning, and authorization as if they were the same problem.

## 12. Known Constraints and Design Decisions

### Entra licensing constraint

The implementation encountered a licensing limitation when assigning synchronized groups directly to the AWS enterprise application. The recorded workaround was to use the Entra provisioning scope based on user and group attributes.

This design avoids depending solely on direct application assignment for provisioning scope. It also makes accurate scoping more important: broad scope settings can result in unintended identities being sent to AWS if filters are incorrect.

### SCIM and group behavior

SCIM provisioning behavior depends on the source attributes, mapping configuration, group structure, and supported target behavior. Nested group membership should not be assumed to behave identically to direct group membership. Validate the actual membership and provisioning behavior in the target environment.

### Environment-specific values

The following values must be replaced when reproducing the project:

- Active Directory domain and OU structure.
- Entra tenant and UPN suffix.
- AWS account ID.
- AWS IAM Identity Center region and access portal URL.
- SCIM endpoint and access token.
- IAM policy names and resource ARNs.

### However, sensitive attributes like ARNs were not redacted as this is just a lab that will be taken down after.

## 13. Evidence and Screenshots

The `screenshots/` directory should provide visual evidence for the major implementation milestones.

Recommended organization:

```text
screenshots/
├── 01-active-directory/
├── 02-entra-cloud-sync/
├── 03-saml-federation/
├── 04-scim-provisioning/
├── 05-identity-center-users-groups/
├── 06-permission-sets/
└── 07-authorization-tests/
```

Use descriptive filenames, for example:

- `cloud-sync-agent-healthy.png`
- `entra-saml-configuration.png`
- `aws-external-idp-configured.png`
- `scim-provisioning-success.png`
- `aws-users-and-groups-provisioned.png`
- `permission-set-account-assignment.png`
- `s3-authorized-access.png`
- `s3-unauthorized-access-denied.png`

Only include screenshots that were actually captured. Redact secrets and sensitive identifiers before committing them.

## 14. Reproduction Notes

To reproduce the implementation in another environment:

1. Prepare an Active Directory domain and create the required users and security groups.
2. Configure Microsoft Entra Cloud Sync and verify synchronization.
3. Create the AWS IAM Identity Center enterprise application in Entra ID.
4. Configure SAML metadata exchange between Entra ID and AWS.
5. Test federated sign-in with a dedicated test user.
6. Enable SCIM provisioning in AWS and configure automatic provisioning in Entra ID.
7. Configure and test the intended provisioning scope before enabling the full provisioning cycle.
8. Verify that the required users and groups are present in AWS IAM Identity Center.
9. Create or import the required customer-managed IAM policies.
10. Create permission sets, attach the relevant policies, and assign them to the intended users or groups.
11. Validate both permitted and denied access to the target AWS resources.
12. Capture evidence and document any environment-specific changes.

The detailed configuration notes are in [`docs/Implementation.md`](docs/Implementation.md). Troubleshooting records are in [`docs/troubleshooting.md`](docs/troubleshooting.md), and the security review is in [`docs/Security%20documentation.md`](docs/Security%20documentation.md).


## 15. Author

**Yusuf Isiaq**

- GitHub: [github.com/yusufisiaqcyber](https://github.com/yusufisiaqcyber)
- LinkedIn: [linkedin.com/in/cybernuggetz](https://www.linkedin.com/in/cybernuggetz/)

---

*This repository documents a hands-on hybrid identity implementation. Environment-specific settings, policy contents, and screenshots should be reviewed before reusing the configuration in another environment.*
*This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.