_**Deployment Plan Overview: This plan covers setting up and configuring the resources necessary to deploy the banking system covered in Task 2 Milestone 1.**_

_**1. initial setups:**_

_**Set up AWS Key Management Service (KMS):**_

_**Sign in to AWS management console**_
_**Navigate to KMS**_
_**Create key and choose key type - Symmetric or Asymmetric. Both have advantages and disadvantages that the bank would need to weigh before choosing which one...**_
_**note: alternately the bank could use symmetric for some stuff and asymmetric for other stuff**_
_**Enter key details and set up key administration and usage permissions**_
_**Set up Amazon S3 with Server-Side Encryption:**_

_**Navigate to S3 on the AWS management console**_
_**Create new storage buckets for all bank information - Could do one large bucket with several folders or could separate by department depending on size of bank and amount of data needed to be stored**_
_**name bucket(s) so that organization is clear**_
_**select region (maybe a good idea to do US for this one?)**_
_**configure settings to block public access to all buckets**_
_**in default encryption section, enable and choose AWS-KMS for all buckets *Select the KMS key and click create bucket(s)**_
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

_**Set up KMS for IT infrastructure (make new keys as done previously in other steps/departments**_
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

**In starting deployment of the model, I created an individual key for each department in the bank, as well as a generic bank key in AWS KMS:**
<img width="1431" alt="Screenshot 2024-08-20 at 4 28 34 PM" src="https://github.com/user-attachments/assets/ab487a21-cc11-4335-a295-d1b4d468fa22">
Note that some keys are symmetric and some are asymmetric keys. It was determined that certain departments might benefit from the differing types of key and that it might be best to use a mix of symmetric and asymmetric keys in this case. 

**Next: Creating S3 Buckets for each department**




