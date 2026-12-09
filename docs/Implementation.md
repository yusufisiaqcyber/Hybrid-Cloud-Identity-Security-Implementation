## Step by step implementation ##

In AD, Create OUs, users and groups

In cloud, create a new user named cloudsync-admin, under assignment, add the role Hybrid identity administrator. Login in with the newly created user
to chnage password and enable MFA.
Go to Microsoft Entra Connect -> cloudsync -> new configuration -> AD to microsoft Entra ID sync -> view active agents -> download on-premises agent
After downloading, copy the .exe file into the AD, initiate it and fill it using the created cloudsync account UPN. Fill in the details and for the 
gMSA, run whoami on the powershell. paste it with your password.

BAck to the cloud -> Microsoft Entra Connect -> cloudsync -> new configuration -> AD to microsoft Entra ID sync -> view active agents -> select
the created cybernuggetz.iam agent. 

## Configure SAML SSO in Entra ID to AWS ##

In the Entra admin center, go to Enterprise Applications → New application, search for and add AWS IAM Identity Center

Configure SAML: Enter the application, select Single sign-on → SAML.

Upload Metadata: On the AWS IAM Identity Center console, obtain the AWS SSO SAML metadata file, upload it to Entra ID to automatically 
populate the Identifier and Reply URL. ( check below on how to get the metadata)

Download Entra Metadata: In Entra ID, download the Federation Metadata XML and save it for uploading to AWS in the next step.

Assign Users/Groups: In the Entra application's Users and groups, first assign the AD-synced security groups (such as AWS-Account1-Administrators) 
to this application. Note: SCIM only syncs users/groups that have been assigned to the application .


## In aws, navigate to IAM Identity Centre which will will be seen at the bottom left-hand of the page after scrolling. ##

On the Settings page, choose the Identity source tab, and then choose Actions > Change identity source.

On the Choose identity source page, select External identity provider, and then choose Next.

On the Configure external identity provider page, under Service provider metadata, choose Dual-stack.

In the same section, locate the AWS access portal sign-in URL value and copy it. This will be pasted in Entra under the Sign On URL

on the Entra: On the Set up Single Sign-On with SAML page, in the SAML Certificates section, next to Federation Metadata XML, 
choose Download to save the metadata file to your system. You will need to upload this file when prompted in the next step.

Back in AWS: On the Configure external identity provider page, in the Identity provider metadata section, under IdP SAML metadata, 
choose the Choose file button, and select the identity provider metadata file that you downloaded from Microsoft Entra ID


## To test if the federation is working, manually assign a test user to the created AWS application in Entra ##

Navigate to Enterprise Application -> AWS Identity Centre -> Assign Users and groups -> Add users/groups -> user/none selected -> assign a user 
from the options. Use this assigned user to login into aws portal to check the federation.

## Due to licensing limitation, I can not assign group to the created AWS application so, I am going to use the  SCIM scope provisioning workaround
Microsoft's own AWS IAM Identity Center provisioning documentation explicitly supports two ways of defining provisioning scope:
1. Sync only assigned users and groups.
2. Sync all users and groups, with attribute-based scoping filters.
and the second is what i am going to use. It allows you to avoid assigning AD groups to the AWS enterprise application, which is where
Entra licensing restriction occurs.Instead, you control which identities are provisioned using their attributes.

In aws, navigate to IAM Identity Centre which will will be seen at the bottom left-hand of the page after scrolling -> setting -> Identity Source ->
provisioning -> enable automatic provisioning -> copy the SCIM enpoint and access token.

Back in entraId, navigate to Enterprise appliation -> AWS Identity Centre -> Choose Provisioning -> In Provisioning Mode select Automatic.

Under Admin Credentials, in Tenant URL paste in the SCIM endpoint URL value you copied earlier. In Secret Token, paste in the Access token value.

Choose Test Connection. You should see a message indicating that the tested credentials were successfully authorized to enable provisioning.

Choose Save.
 

Under the Provision navigate to scoping filter and edits its values. Change the scope assignment from Change:

Sync only assigned users and groups

To:

Sync all users and groups. 

And the scope attibutes:
for User; add atttribute = userprincipalname, operator = ENDS_WITH, value = @yusufisiaqcybergmail.onmicrosoft.com
for group; add attributes = securityEnabled, operator = EQUALS, value = True
review and create the Scoping filters. select provision on demand to provision and selected users. If it works, then, run the provision afterward.


## Adding permissions to the groups/users ###

Click permission set -> create permission set -> predefined permission set and select a permission -> next and create the permission set.
Click AWs Accounts -> select account to assign user/group -> select user/group -> Assign the permission set and create.

## To assign custom persmission to groups ##

In IAM Identity Centre, Click permission set -> create permission set -> custom permission -> next and create the permission set.
In IAM console, navigate to policies and create a policy. 
Back in IAM Identity Centre, click the custom permission you created -> Customer managed Policy -> Attach policy and search for the policy you created 
in IAM console. 
Click AWs Accounts -> select account to assign user/group -> select user/group -> Assign the permission set and create. Test the assigned users.
A user will need to assume the role which is equivalent of PermissionSet, If you want a user to have multiple permission while signed in as a particular role, you can attach many policies to a single permissionset. 

