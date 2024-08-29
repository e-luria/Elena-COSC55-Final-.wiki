# **Project Implementation:**

## **Step 1: Creating IAM User Identities and Roles**

The first step in implementing this system is to create IAM roles for each department in the bank.  Unfortunately, IAM is a blocked service in AWS Learner Lab, which has limited my ability to fully deploy this system. 

I would create four roles, one for each department: Customer Service Employee, IT Department Employee, Internal Auditing and Compliance Department employee, and Lending, Finance, and Accounting Department Employee.  

Below are the following permissions that I would give each employee role and what those permissions would allow:

**IT Department Role:**

s3:ListBucket - List objects in the IT department’s bucket.

s3:GetObject - Retrieve objects from the IT department’s bucket.

s3:PutObject - Upload objects to the IT department’s bucket.

s3:DeleteObject - Delete objects from the IT department’s bucket.

s3:ListAllMyBuckets - List all buckets (optional, for broader visibility)

kms:ListAliases - List KMS key aliases.

kms:Encrypt - Encrypt data using the IT department’s KMS key.

kms:Decrypt - Decrypt data using the IT department’s KMS key.

kms:ReEncrypt* - Re-encrypt data using the IT department’s KMS key.

kms:GenerateDataKey* - Generate data keys using the IT department’s KMS key.

cloudtrail:LookupEvents - View CloudTrail logs for IT-related activities.

iam:ListUsers - View IAM users.

iam:ListRoles - View IAM roles.

iam:AttachRolePolicy - Attach policies to roles.

iam:PutRolePolicy - Add inline policies to roles.

**Step 2: Creating KMS Keys for each department**

**Step 3: Creating S3 Buckets for each department**

**Step 4: Setting up and configuring CloudTrails**

**Step 5: Setting up AWS artifact**

**Step 6: Setting up Amazon Macie**

**Step 7: Setting up AWS Audit Manager**



-how it was implemented, how it works, include screenshots to demonstrate success
