**Deployment Plan Overview:**
This plan covers setting up and configuring the resources necessary to deploy the banking system covered in Task 2 Milestone 1.

**1. initial setups:**

Set up AWS Key Management Service (KMS):
* Sign in to AWS management console
* Navigate to KMS
* Create key and choose key type - Symmetric or Asymmetric.  Both have advantages and disadvantages that the bank would need to weigh before choosing which one...
* note: alternately the bank could use symmetric for some stuff and asymmetric for other stuff
* Enter key details and set up key administration and usage permissions

Set up Amazon S3 with Server-Side Encryption:
* Navigate to S3 on the AWS management console
* Create new storage buckets for all bank information - Could do one large bucket with several folders or could separate by department depending on size of bank and amount of data needed to be stored
* name bucket(s) so that organization is clear
* select region (maybe a good idea to do US for this one?)
* configure settings to block public access to all buckets
* in default encryption section, enable and choose AWS-KMS for all buckets
*Select the KMS key and click create bucket(s)

Set up CloudTrail:
* navigate to CloudTrail console on AWS and create trail
* configure to apply to all regions
* Choose an S3 bucket to use for log storage or create one for this purpose
*configure other settings and finish creating the trail 

**By Department:**

**1. Customer Service:**

Set up AWS IAM:
* on AWS navigate to IAM and create role
* configure type of trusted entity, continue to permissions
* attach policies to define permissions for customer service applications
* fill out rest of fields (tags, name, etc.)

Set up AWS Secrets manager:
* Navigate to secrets manager on AWS and click Store a new secret
* Configure secret type, fill out other fields (name the secret, optional tags) and do this for the secrets needed for customer service
* configure automatic rotation to be more secure

* note: CloudTrail does not need additional configuration specifically for customer service 

**2. Lending and Credit:**

* KMS is already set up but can be configured additionally if it is determined that a new key or different type would be useful for lending and credit operations

Set up Amazon RDS (with encryption at rest):
* Navigate to RDS in the AWS management console
* click to create a database for credit and lending information
* select the database engine and instance type
* enter name and credentials for database
* enable encryption in the encryption sections and select the KMS created earlier
* compete the remaining setups steps and click to create database

AWS CloudHSM:
* navigate to CloudHSM in the AWS management console
* click to create cluster
* chose type, configure settings
* click next, review settings, finish creating
* configure HSMs after creating to integrate with banking applications and other settings/services

**3. Finance and Accounting:**

*create new key setting/new key in KMS if desired
*create new S3 bucket with SSE if a separate bucket is desired for the finance and accounting department

Set up AWS Secrets Manager for finance and accounting secrets:
* same steps as in general setup but modify as needed based on differing types of secrets that are used in this department/ differing credentials

**4. Compliance and Risk Management:**

Set up AWS Config:
* navigate to Config in AWS management console
* click get started
* choose the resources (buckets, keys, secrets, etc.) to be recorded and configure the delivery channels
* click next and confirm to finish the process --> starts recording the configuration changes

* if desired, set up CloudTrail for compliance.  This can alternately be done in the initial setup (so might already be done depending on how the user sets up the trail in the first place)

Set up AWS IAM for compliance and risk management:
* on AWS navigate to IAM and create role
* configure type of trusted entity, continue to permissions
* attach policies to define and enforce policies for compliance and risk management

**5. IT and Systems:**

* Set up KMS for IT infrastructure (make new keys as done previously in other steps/departments

Set up AWS Lambda (with encryption)
* navigate to Lambda in the AWS management console 
* create function and select the authoring method 
* configure function settings and upload code needed to maintain bank's online systems
* configure encryption under environment variables by selecting the KMS key for encrypting environment variables
*click to finish creating function

Set up Amazon RDS for IT infrastructure: 
* navigate to RDS in AWS console 
* click to create new database 
* choose desired engine and instance type 
* enter name and credentials for IT department database in settings section
* under encryption, enable encryption and select KMS key created earlier in setting up this department
* finish the remaining setup to create the database

AWS CloudHSM for IT infrastructure:
* note: if separate CloudHSM is desired for this department then do the following: 
* navigate to CloudHSM in the AWS management console
* click to create cluster
* chose type, configure settings as desired for IT department
* click next, review settings, finish creating
* configure HSMs after creating to integrate with banking applications and other settings/services applicable to this department 

Set up AWS Shield:
* Navigate to AWS Shield in the management console
* choose advanced shield protection level
* follow the setup steps and configure protections

**6. Internal Auditing:**

* CloudTrail should already be setup for this but if need be, go back and reconfigure 
* AWS Config should already be setup for auditing purposes, go back and reconfigure if needed 
 
Set up AWS IAM for auditing department :
* on AWS navigate to IAM and create role
* configure type of trusted entity, continue to permissions
* attach policies to define permissions for auditing applications
* fill out rest of fields (tags, name, etc.)

**Cross-departmental set-up:**

* double check to ensure that all departments use KMS to encrypt sensitive data and that they regularly review and rotate keys in order to maintain high standard of security
* Make use of secrets manager across departments to manage and rotate secrets securely

*configure secret access permissions based on department needs (least privilege principle)
* double check that all S3 buckets are using server-side encryption
