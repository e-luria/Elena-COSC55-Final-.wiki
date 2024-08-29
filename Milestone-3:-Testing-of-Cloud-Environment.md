## System Testing:

**In order for this cloud security solution to be fully functioning, the following systems must be working properly:**

* AWS Key Management Service
* S3
* CloudTrails
* Artifact
* Amazon Macie
* AWS Audit Manager

**Testing AWS KMS and S3 Buckets:**  

If AWS Learner Lab allowed for us to use IAM, I would first make sure that users in each department of the bank only have access to their own department AWS KMS key as well as the general bank one, and would thus double check key permissions in testing.  (Live laugh love learner lab)

All of the S3 buckets have the same permissions settings in my test deployment, just with different keys.  If I had full AWS access, I would create an IAM identity for each department such that those in each department could access their own S3 bucket with full access as well as the general bank-wide S3 bucket, and make access to other buckets dependent on which department it is.  (e.g. auditing department and IT departments may have read-only access to certain other buckets as well).  These IAM identities would warrant testing to make sure that proper users can and cannot access certain buckets.  

Because each of the buckets and keys has the same permissions for this test deployment (in lieu of having IAM to change permissions and make this more department specific, etc.), I have opted to test only one bucket and the key associated with it (since if one works, they all should work given that they have the exact same settings other than having different keys). 

Testing the general bank bucket:

proof of the bucket existing in a basic sense:

<img width="477" alt="Screenshot 2024-08-29 at 10 15 16 AM" src="https://github.com/user-attachments/assets/6150102f-143e-47d3-8a29-a8ff39620306">

double-checking that Server-side encryption is enabled and that the proper key is being used:
<img width="456" alt="Screenshot 2024-08-29 at 10 16 09 AM" src="https://github.com/user-attachments/assets/f939c622-4fc4-4ea9-88b5-d7170e109329">

after clicking on the long key name, I can see that this is, in fact, the correct KMS key (general bank key) :
<img width="501" alt="Screenshot 2024-08-29 at 10 16 57 AM" src="https://github.com/user-attachments/assets/14a21fc6-2223-43d2-bc58-4eabc416d1c6">

Making sure public access is blocked in permissions:

<img width="335" alt="Screenshot 2024-08-29 at 10 17 57 AM" src="https://github.com/user-attachments/assets/e42c324d-f0f8-4b48-b8e2-90d446674519">

Testing upload of a file to make sure that it works:

For this I opted to upload this image:
<img width="387" alt="Screenshot 2024-08-29 at 10 24 22 AM" src="https://github.com/user-attachments/assets/63d14078-2a59-4a1e-b0fc-d892af470d95">

proof of file upload into the bucket:
<img width="713" alt="Screenshot 2024-08-29 at 10 19 54 AM" src="https://github.com/user-attachments/assets/2ffc5d0b-1c90-4d3a-be2e-d74ad1a8690e">

After clicking on the object and toggling to "properties", I was able to validate that the object was encrypted using the general bank key as prescribed, which shows not only that the key works, but also that the bucket encryption settings are functioning properly:

<img width="685" alt="Screenshot 2024-08-29 at 10 20 51 AM" src="https://github.com/user-attachments/assets/db8a5ec8-d309-4642-84a2-cb40859fc49d">

testing that I am able to download the object:
Below is the downloaded file, retrieved from the bucket.  

<img width="704" alt="Screenshot 2024-08-29 at 10 24 43 AM" src="https://github.com/user-attachments/assets/8ade1b51-bade-4be8-9bf4-18b216817c84">


For the reasons listed above at the top of this section, instead of running these tests on every bucket and every key, I have opted to just do this on one bucket/key pair.  This also makes it such that readers need not watch me upload and download an image of pikachu five more times in pretty-much identical buckets (you're welcome).

**Testing CloudTrails:**

Making sure that the trails are running and logging events:

Below is a picture of the CloudTrails Dashboard, which shows that the CloudTrails I deployed are logging. 
<img width="560" alt="Screenshot 2024-08-29 at 10 45 43 AM" src="https://github.com/user-attachments/assets/722e3b69-743c-4776-85a4-dc5af22ef657">

If we had access to IAM, I would change permissions for the cloud trails by department and toggle the controls such that each CloudTrail monitors different, department-specific, management and data events and make it such that only certain IAM identities have access to the trail log information.  In this case, I am unable to do this, but am at the very least able to make sure that these trails are logging events. 

Below is showing that the trails are running properly and logging events:
<img width="597" alt="Screenshot 2024-08-29 at 10 48 57 AM" src="https://github.com/user-attachments/assets/3fa89a59-c90f-4980-8537-86eef6379634">

**Testing Artifact:**

In order to make sure that artifact is functioning, I checked the artifact "account agreements" tab, which shows as below that the AWS Business Associate Addendum agreement is active.  The agreement showing as "active" means that this agreement between the user (in this case me/the bank) and AWS is in place: this is essentially an addendum to the AWS customer agreement and governs the use of AWS services in connection with personal information (in this case customer information such as Social Security numbers).

<img width="1425" alt="Screenshot 2024-08-29 at 9 39 56 AM" src="https://github.com/user-attachments/assets/e0e7d018-ba2b-4f7d-8def-808d65695d33">

**Testing Amazing Macie and AWS Audit Manager:**

Please note that because AWS Audit Manager and Amazon Macie are off-limits to AWS Learner Lab users, I was unable to delay or test these services in reality; I have instead opted to list out how I would go about testing these two services below:

**Amazon Macie testing procedure:**

In order to test Amazon Macie, I would create a job that is set with S3 Buckets as the data source, selecting all of the  department data buckets to be analyzed.  

Next, I would configure the job settings such that Macie is classifying sensitive data.

I would then run the job, and make sure that it runs.  Next, I would see if sensitive data was detected.  As there is no sensitive data in the buckets at the moment, it should come up empty.  Next, I would create a test file that appears to be sensitive user information and upload it to several of the S3 buckets.  I would then repeat this test and make sure that Macie picks up on the information and reports it in the findings report.  

**AWS Audit manager testing procedure:**

In order to make sure that Audit Manager is correctly collecting and managing compliance evidence, I would do the following (as per milestone 3 task 1):

I would create an assessment for each framework being implemented, those being the following:

* PCI-DSS (Payment Cart Industry Data Security Standard), which focuses on securing cardholder data and includes requirements around encryption, access controls, and regular audits.
* AWS Foundational Security Best Practices which is a more general management framework that focuses on overall security posture and best practices
* ISO 27001: This is a framework that focuses on managing and protecting sensitive information.

For each of these assessments, I would select to include all resources and services used in this project, and configure automatic evidence collection in the assessment configurations. 

In order to make sure that this system is running correctly, I would monitor assessment results and evidence collected by AWS Audit Manager to make sure the system is running as expected and are that assessment results are complete and accurate.   