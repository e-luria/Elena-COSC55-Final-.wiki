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

Now that IAM permissions are set (including bucket access policies) and the necessary KMS keys are created, we can create S3 Buckets.

Amazon S3 (Simple Storage Service) is a scalable object storage service that allows you to store and retrieve large amounts of data (such as documents, images, and backups).  Each storage unit in S3 is referred to as a bucket; buckets can be configured with various permissions, policies, and lifecycle rules.  For data security purposes, S3 offers Server-Side Encryption (SSE) which automatically encrypts data at rest using a key, in this case the AWS KMS keys created in step 1 of this implementation.  

Below is setting up each bucket and double checking that it uses the correct departmental KMS key for SSE:

General Bank Bucket:

Bucket created:

![image](https://github.com/user-attachments/assets/10f759f2-29bf-4d2d-958e-f6f41dc9f82d)

Checking that it uses the general bank key:

key ID:

<img width="601" alt="Screenshot 2024-08-29 at 7 37 14 PM" src="https://github.com/user-attachments/assets/f63be6df-52e0-416c-ad5b-1359bc535aec">

Clicking on ID confirms this is the general bank key:

<img width="624" alt="Screenshot 2024-08-29 at 7 37 36 PM" src="https://github.com/user-attachments/assets/37ccf9da-03d6-4677-947f-1a73951718fe">

Customer Service Bucket:

Bucket created:

![image](https://github.com/user-attachments/assets/04570dc5-1cb3-4b42-b8a0-b39a6fc8d27a)

Checking that it uses the correct key:

(confirmed:)

<img width="604" alt="Screenshot 2024-08-29 at 7 39 07 PM" src="https://github.com/user-attachments/assets/ef744869-fc81-44de-b004-ff0e9996ccad">

Compliance and Auditing Bucket:

Bucket created:

![image](https://github.com/user-attachments/assets/7b4cbd8f-2d9d-40c4-a222-995c6269a153)

Checking that it uses correct key:

<img width="586" alt="Screenshot 2024-08-29 at 7 41 23 PM" src="https://github.com/user-attachments/assets/4e2fdd2d-2f5f-4e3e-af84-440062888da7">

IT Bucket:

Bucket created:

![image](https://github.com/user-attachments/assets/25f172ee-e05a-4396-9922-8c4dd899a602)

Checking that it uses the correct key:

<img width="600" alt="Screenshot 2024-08-29 at 7 41 57 PM" src="https://github.com/user-attachments/assets/939b89f4-c469-4ee4-aedc-e3cf5fa1ed1b">

Lending, Finance, and Accounting Bucket:

Bucket created:

![image](https://github.com/user-attachments/assets/35fb8f95-d9b3-47a2-abc5-4f332733a720)

Checking that it uses the correct key:

<img width="599" alt="Screenshot 2024-08-29 at 7 42 20 PM" src="https://github.com/user-attachments/assets/34c936b3-0cf8-48a0-9ec9-52cb2d380cef">

Now that it is confirmed that each S3 Bucket is created and using the departmet-specific key, we can go back to IAM and make sure that each role has access to the role-specific bucket. (Again, Learner Lab limit on IAM means that I am unable to do this).  This will make it such that each bucket is accessible to only those who it pertains to.

These buckets serve as the data storage units for each banking department.   

## **Step 4: Setting up and configuring CloudTrails**

Next, I created a CloudTrail for each department as well as a CloudTrail for  bank-wide operations.  Please note the Learner Lab limits the number of CloudTrails and thus I was not able to create a CloudTrail for the last department on the list (in this case, Lending, Finance, and Accounting).  In order to fully deploy the system, I would create a CloudTrail for this department as I have done for the others. 

AWS CloudTrail is a service that enables you to monitor and log API activity across your AWS account.  It records actions taken by users/roles, providing detailed event logs that include information such as time of the action, who performed it, and what resources they acted upon.  This allows for auditing and analysis in order to monitor security and compliance as well as to recognize and identify suspicious behavior.  

CloudTrail for General Bank:

dashboard and settings:
Note that the trail is set to log both management and data events related to the S3 bucket of the general bank.  The other department CloudTrails are set to do so as well, just for their specific S3 buckets.

<img width="673" alt="Screenshot 2024-08-29 at 8 02 47 PM" src="https://github.com/user-attachments/assets/89bb9eb7-8cd0-472e-9721-c8b04ffa5247">

<img width="635" alt="Screenshot 2024-08-29 at 8 03 29 PM" src="https://github.com/user-attachments/assets/e948c67e-dbf7-4e99-83a6-5601aea8bf8f">

Customer Service cloudtrail:

<img width="488" alt="Screenshot 2024-08-29 at 8 06 24 PM" src="https://github.com/user-attachments/assets/ac4d1fe7-eec2-4233-8a27-13c438d3002a">

<img width="627" alt="Screenshot 2024-08-29 at 8 07 07 PM" src="https://github.com/user-attachments/assets/fe8258c3-b4de-4936-b9d5-57aae863a36c">

Compliance and Auditing CloudTrail:

<img width="539" alt="Screenshot 2024-08-29 at 8 07 20 PM" src="https://github.com/user-attachments/assets/4702b60f-9cd1-4f50-9d05-d985efe3c37f">

<img width="638" alt="Screenshot 2024-08-29 at 8 07 54 PM" src="https://github.com/user-attachments/assets/4602778c-9df6-4611-9dd1-4bec09071a28">

IT CloudTrail:

<img width="459" alt="Screenshot 2024-08-29 at 8 08 10 PM" src="https://github.com/user-attachments/assets/2bc164f2-296e-48dd-9f65-e5c0854e9e88">

<img width="623" alt="Screenshot 2024-08-29 at 8 08 38 PM" src="https://github.com/user-attachments/assets/2d43789a-7b47-4757-8fb7-9c6eaf4c8719">

Each CloudTrail logs to its own read-only S3 bucket, which maintains the integrity of the results.  If learner lab had full IAM access, I would allow all departments access to these buckets (again, on a read-only basis.  No one is editing these logs).  

## **Step 5: Setting up AWS artifact**

Now, it's time to set up more of the auditing and data-handling infrastructure now that the storage, access, and overall logging systems have been set up.

AWS Artifact is a service that provides on-demand access to AWS compliance reports and security documentation.  It offers two main components: Artifact Reports, which include AWS's compliance certifications and audit reports, and Artifact Agreements, which provide access to important agreements like the Business Associate Addendum (BAA) for compliance with certain laws regarding handling of personal information.  AWS Artifact helps organizations verify AWS's adherence to various regulatory and industry standards, which supports the banking organizations own compliance and auditing processes.  

Because the banking organization handles sensitive customer personal information, I have found it fitting to configure Artifact Agreements such that the bank system agrees to the Business Associate Addendum for handling personal information.  Agreeing to this agreement means that the banking organization formally accepts and acknowledges the terms outlined in the agreement, which ensures that both the organization and AWS are aligned on responsibilities and requirements for maintaining compliance with specific regulatory standards.  

Below shows that AWS Business Associate Addendum agreement is active (agreed to ) in AWS Artifact:

![image](https://github.com/user-attachments/assets/d25eab5f-4ab0-4457-bcc9-d6284b5c5591)

## **Step 6: Setting up Amazon Macie**

Amazon Macie is a security service that uses machine learning to automatically discover, classify, and protect sensitive data stored in AWS.  It identifies and alerts you to sensitive information such as personally identifiable information (PII) and financial data, helping to ensure compliance with data protection regulations.  Macie provides insights into data access patterns as well as potential security risks, enabling better safeguarding of data against unauthorized access or misuse. 

Macie is not allowed through AWS Learner Lab, so I can only talk about implementation of it in theoretical terms.

In this banking organization, Macie would be set up such that it would monitor all S3 buckets in the banking system, with the data classification settings set to detect PII and financial data.  This can be scheduled to run at regular intervals or on demand, and in the case of this system, I would set it to run roughly roughly once per day (or more depending on the volume of data in the bank S3 buckets.  More data, more monitoring) in order to make sure that information is being handled and stored correctly.  I would configure alerts to automatically alert managerial users in the case of data being found improperly handled or of a security risk being identified.  

## **Step 7: Setting up AWS Audit Manager**

Similar to Amazon Macie, AWS Audit Manager is not enabled under AWS Learner Lab.  

AWS Audit Manager is a service designed to automate and streamline the process of auditing and compliance management within AWS cloud environments.  It helps organizations continuously assess their AWS resources against compliance frameworks and standards.  Audit Manager collects and organizes evidence automatically, tracking compliance status and automatically generating detailed reports, easing the audit process and making compliance easier. 

Audit Manager allows you to select prebuilt compliance and regulatory frameworks, which in this case comes in handy.  For this cloud solution, there are three frameworks that would be selected in AWS Audit Manager:

1. PCI-DSS (Payment Cart Industry Data Security Standard): This framework is built specifically for systems that handle payment card information, making it critical for this banking system. It focuses on securing cardholder data and includes requirements around encryption, access controls, and regular audits.

2. AWS Foundational Security Best Practices: This is a more general management framework that focuses on overall security posture and provides a set of recommended best practices for securing AWS environments. While it isn't banking specific, it would be helpful for various aspects of the bank system, such as data protection, network security, and access management.

3. ISO 27001: This is a framework that focuses on information security management systems, which helps with managing and protecting sensitive information.
 
The combination of these three types of audit framework form an extremely solid basis for the auditing needs of this banking system. 

**Once these steps have all been completed, the system is fully implemented and functional.**
