**Deployment Plan Overview:**
This plan covers setting up and configuring the resources necessary to deploy the banking system covered in Task 2 Milestone 1.

**1. initial setups:**
 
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
* Sign into AWS console
* Navigate to secrets manager and click Store a new secret
* Configure secret type, fill out other fields (name the secret, optional tags) and do this for the secrets needed for customer service
* configure automatic rotation to be more secure


**2. Lending and Credit:**


**3. Finance and Accounting:**

**4. Compliance and Risk Management:**

**5. IT and Systems:**

**6. Internal Auditing:**

**Cross-departmental set-up:**
