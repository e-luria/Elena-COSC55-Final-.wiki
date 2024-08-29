# **Project Implementation:**

## **Step 1: Creating IAM User Identities and Roles**

The first step in implementing this system is to create IAM roles for each department in the bank.  Unfortunately, IAM is a blocked service in AWS Learner Lab, which has limited my ability to fully deploy this system. 

AWS Identity and Access Management (IAM) is a service that allows you to create and manage users, groups, and roles, and define permissions to control who can access specific resources and what actions they can perform. 

In implementing this project, I would create four roles, one for each department: Customer Service Employee, IT Department Employee, Internal Auditing and Compliance Department employee, and Lending, Finance, and Accounting Department Employee.  

Below are the following permissions that I would give each employee role and what those permissions would allow:

**IT Department Role Permissions:**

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

**Customer Service Role Permissions:**

s3:ListBucket - List objects in the Customer Service bucket.

s3:GetObject - Retrieve customer-related data from the Customer Service bucket.

s3:PutObject - Upload customer-related data to the Customer Service bucket.

s3:DeleteObject - Delete customer-related data (if needed).

kms:ListAliases - List KMS key aliases.

kms:Encrypt - Encrypt data using the Customer Service department’s KMS key.

kms:Decrypt - Decrypt data using the Customer Service department’s KMS key.

kms:GenerateDataKey* - Generate data keys using the Customer Service department’s KMS key.

cloudtrail:LookupEvents - View CloudTrail logs related to customer service activities (optional, for troubleshooting).

**Lending/Finance/Accounting Department Permissions:**

s3:ListBucket - List objects in the Lending/Finance/Accounting bucket.

s3:GetObject - Retrieve financial data from the Lending/Finance/Accounting bucket.

s3:PutObject - Upload financial data to the Lending/Finance/Accounting bucket.

s3:DeleteObject - Delete financial data (if needed).

kms:ListAliases - List KMS key aliases.

kms:Encrypt - Encrypt data using the Lending/Finance/Accounting department’s KMS key.

kms:Decrypt - Decrypt data using the Lending/Finance/Accounting department’s KMS key.

kms:GenerateDataKey* - Generate data keys using the Lending/Finance/Accounting department’s KMS key.

cloudtrail:LookupEvents - View CloudTrail logs related to financial and accounting activities (optional, for troubleshooting).

**Internal Auditing and Compliance Role Permissions:**

s3:ListBucket - List objects in all departmental buckets (if necessary for auditing).

s3:GetObject - Retrieve data from all departmental buckets for auditing purposes.

kms:ListAliases - List KMS key aliases (for auditing purposes).

kms:Decrypt - Decrypt data using any KMS key (for auditing purposes).

cloudtrail:LookupEvents - Access and review CloudTrail logs for all departments.

cloudtrail:GetEventSelectors - View event selectors for trails.

cloudtrail:DescribeTrails - Describe CloudTrail trails.

iam:GetPolicy - Get IAM policies to review permissions.

iam:GetPolicyVersion - Get IAM policy versions to review changes.
Best Practices


By creating roles, individual employees would then become users assigned a role and the role's permissions would automatically govern their actions (as specified above) in the AWS cloud environment.  

## **Step 2: Creating KMS Keys for each department**

The next item of business in implementing my security solution is to create an AWS KMS key for each department as well as one that is a general bank key (for encrypting anything is needed across all departments/bank-wide).

Creating the general interdepartmental bank key:

![image](https://github.com/user-attachments/assets/de1ab22d-3a08-4399-bcaa-53c506d11c8d)

Creating the Customer Service key:

![image](https://github.com/user-attachments/assets/cb769d63-a527-480b-a053-be9ad3e0a763)

Creating the Compliance and Auditing key:

![image](https://github.com/user-attachments/assets/fe028403-9665-4120-91d2-6e2c2f2160a3)

Creating the IT department key:

![image](https://github.com/user-attachments/assets/b4ee98a6-49ec-4b9e-969f-10b02047bdda)

Creating the Lending, Finance, and Accounting key:

![image](https://github.com/user-attachments/assets/f1456617-bb1d-4861-9f5f-a50edb3e46e1)


All of these keys were created as symmetric keys, which means that data is both encrypted and decrypted using a single key.  

If IAM was enabled on AWS Learner Lab, I would set key policies such that only the IAM role that pertained to the department of the key would be able to access it (e.g. only the IT employee role would have permission to access the IT key).  For the general bank-wide key, all roles would be allowed access.

By allowing IAM roles to only access their own department's key, this system would enforce the principle of least-privilege when it comes to information handling.  

## **Step 3: Creating S3 Buckets for each department**

## **Step 4: Setting up and configuring CloudTrails**

## **Step 5: Setting up AWS artifact**

## **Step 6: Setting up Amazon Macie**

## **Step 7: Setting up AWS Audit Manager**



-how it was implemented, how it works, include screenshots to demonstrate success
