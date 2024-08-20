_**Deployment Plan Overview: This plan covers setting up and configuring the resources necessary to deploy the banking system covered in Task 2 Milestone 1.**_

_**1. initial setups:**_

_**Set up CloudTrail:**_

_**navigate to CloudTrail console on AWS and create trail**_
_**configure to apply to all regions**_
_**Choose an S3 bucket to use for log storage or create one for this purpose *configure other settings and finish creating the trail**_
_**By Department:**_

_**1. Customer Service:**_

_**Set up AWS IAM:**_

_**on AWS navigate to IAM and create role**_
_**configure type of trusted entity, continue to permissions**_
_**attach policies to define permissions for customer service applications**_
_**fill out rest of fields (tags, name, etc.)**_
_**Set up AWS Secrets manager:**_

_**Navigate to secrets manager on AWS and click Store a new secret**_

_**Configure secret type, fill out other fields (name the secret, optional tags) and do this for the secrets needed for customer service**_

_**configure automatic rotation to be more secure**_

_**note: CloudTrail does not need additional configuration specifically for customer service**_

_**2. Lending and Credit:**_

_**KMS is already set up but can be configured additionally if it is determined that a new key or different type would be useful for lending and credit operations**_
_**Set up Amazon RDS (with encryption at rest):**_

_**Navigate to RDS in the AWS management console**_
_**click to create a database for credit and lending information**_
_**select the database engine and instance type**_
_**enter name and credentials for database**_
_**enable encryption in the encryption sections and select the KMS created earlier**_
_**compete the remaining setups steps and click to create database**_
_**AWS CloudHSM:**_

_**navigate to CloudHSM in the AWS management console**_
_**click to create cluster**_
_**chose type, configure settings**_
_**click next, review settings, finish creating**_
_**configure HSMs after creating to integrate with banking applications and other settings/services**_
_**3. Finance and Accounting:**_

_***create new key setting/new key in KMS if desired *create new S3 bucket with SSE if a separate bucket is desired for the finance and accounting department**_

_**Set up AWS Secrets Manager for finance and accounting secrets:**_

_**same steps as in general setup but modify as needed based on differing types of secrets that are used in this department/ differing credentials**_
_**4. Compliance and Risk Management:**_

_**Set up AWS Config:**_

_**navigate to Config in AWS management console**_

_**click get started**_

_**choose the resources (buckets, keys, secrets, etc.) to be recorded and configure the delivery channels**_

_**click next and confirm to finish the process --> starts recording the configuration changes**_

_**if desired, set up CloudTrail for compliance. This can alternately be done in the initial setup (so might already be done depending on how the user sets up the trail in the first place)**_

_**Set up AWS IAM for compliance and risk management:**_

_**on AWS navigate to IAM and create role**_
_**configure type of trusted entity, continue to permissions**_
_**attach policies to define and enforce policies for compliance and risk management**_

_**5. IT and Systems:**_
_**Set up AWS Lambda (with encryption)**_

_**navigate to Lambda in the AWS management console**_
_**create function and select the authoring method**_
_**configure function settings and upload code needed to maintain bank's online systems**_
_**configure encryption under environment variables by selecting the KMS key for encrypting environment variables *click to finish creating function**_
_**Set up Amazon RDS for IT infrastructure:**_

_**navigate to RDS in AWS console**_
_**click to create new database**_
_**choose desired engine and instance type**_
_**enter name and credentials for IT department database in settings section**_
_**under encryption, enable encryption and select KMS key created earlier in setting up this department**_
_**finish the remaining setup to create the database**_
_**AWS CloudHSM for IT infrastructure:**_

_**note: if separate CloudHSM is desired for this department then do the following:**_
_**navigate to CloudHSM in the AWS management console**_
_**click to create cluster**_
_**chose type, configure settings as desired for IT department**_
_**click next, review settings, finish creating**_
_**configure HSMs after creating to integrate with banking applications and other settings/services applicable to this department**_
_**Set up AWS Shield:**_

_**Navigate to AWS Shield in the management console**_
_**choose advanced shield protection level**_
_**follow the setup steps and configure protections**_
_**6. Internal Auditing:**_

_**CloudTrail should already be setup for this but if need be, go back and reconfigure**_
_**AWS Config should already be setup for auditing purposes, go back and reconfigure if needed**_
_**Set up AWS IAM for auditing department :**_

_**on AWS navigate to IAM and create role**_
_**configure type of trusted entity, continue to permissions**_
_**attach policies to define permissions for auditing applications**_
_**fill out rest of fields (tags, name, etc.)**_
_**Cross-departmental set-up:**_

_**double check to ensure that all departments use KMS to encrypt sensitive data and that they regularly review and rotate keys in order to maintain high standard of security**_
_**Make use of secrets manager across departments to manage and rotate secrets securely**_
_***configure secret access permissions based on department needs (least privilege principle)**_

_**double check that all S3 buckets are using server-side encryption**_

**Cloud Solution Deployment:**

**1. In starting deployment of the model, I created an individual key for each department in the bank, as well as a generic bank key in AWS KMS:**
<img width="1431" alt="Screenshot 2024-08-20 at 4 28 34 PM" src="https://github.com/user-attachments/assets/ab487a21-cc11-4335-a295-d1b4d468fa22">


**2. Creating S3 Buckets for each department**
I first created a generic bucket for the entire bank: anything that needs to be accessible by all departments, and set it up with server-side encryption using the general bank key (non-department specific)
<img width="847" alt="Screenshot 2024-08-20 at 4 47 04 PM" src="https://github.com/user-attachments/assets/c8912073-a8b8-4a6d-88e8-6797a90362fa">
Bucket notes: the bucket has versioning enabled in order to store backups should something get deleted.  All of the buckets created for this have public access blocked.  

**Creating buckets in similar manner for the other departments (using the corresponding keys):**
customer service department:
<img width="841" alt="Screenshot 2024-08-20 at 4 50 32 PM" src="https://github.com/user-attachments/assets/0c56c197-47df-4b37-b7b8-c442c9b078f2">
Lending and credit department:
<img width="820" alt="Screenshot 2024-08-20 at 5 01 05 PM" src="https://github.com/user-attachments/assets/424e3c5d-826d-45c0-8cd5-068566c8aa32">

Finance and accounting department:
<img width="845" alt="Screenshot 2024-08-20 at 5 02 10 PM" src="https://github.com/user-attachments/assets/294b9c42-d6be-4a49-a5d2-c64fe541749e">

Compliance and risk management department:
<img width="825" alt="Screenshot 2024-08-20 at 5 02 48 PM" src="https://github.com/user-attachments/assets/dc769bb9-52e9-43c2-b4e9-21d8e17725d4">

IT and systems department: 
<img width="834" alt="Screenshot 2024-08-20 at 4 57 08 PM" src="https://github.com/user-attachments/assets/3e704dcf-3bcb-41bc-b0fc-bbe03f904583">

Internal auditing department:
<img width="849" alt="Screenshot 2024-08-20 at 4 53 23 PM" src="https://github.com/user-attachments/assets/8411364e-0375-4cb5-9a59-ef4a178591bc">

Next: set up AWS config 
<img width="1013" alt="Screenshot 2024-08-20 at 6 19 45 PM" src="https://github.com/user-attachments/assets/4254a07b-ec89-4cf1-86f6-a172c4be83c8">
shown above is the AWS config dashboard after having set up the service.  

Note: AWS did not allow me to create IAM roles or groups- it appears that our version of learner lab does not allow this

However, I would define the following permissions for each department:

Compliance and risk management:
Internal auditing: 
-access and ability to edit settings for audit department cloud-Trail
-ability to read and edit the auditing department bucket
-read-only for custom service cloudTrail 
-read-only for risk management cloutTrail 


Customer Service:
-admin access to specific database of customer information and customer transaction histories, etc.
-full access to customer service bucket 
-access to read the customer service cloudTrail which would specifically track and log API activity related to customer service applications to detect unauthorized activity
such as changes or access







