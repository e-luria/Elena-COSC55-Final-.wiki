###  **In order to scale the project to be more fitting for a solo project, I have made a few changes to system design moving from milestone 2 to milestone 3, which are detailed below:**

**First, the banking organization's departments have been consolidated to the following:**

1. Customer service
2. compliance and internal auditing
3. Lending, finance, and accounting
4. IT and systems 

**Next, the list of resources used by this banking organization has changed slightly in alignment with a list of those resources more compatible with AWS learner lab:**

The project will continue to use AWS Key Management Service, S3 Buckets, and Amazon CloudTrail, but will now also make use of AWS audit manager, AWS artifact, and Amazon Macie.  

**Updated system model:**
<img width="616" alt="Screenshot 2024-08-26 at 2 26 22 PM" src="https://github.com/user-attachments/assets/7acb188c-18c2-496b-9108-c602513cfae0">

Link to the updated model: https://app.diagrams.net/?src=about#LCOSC%2055%20model%202#%7B%22pageId%22%3A%22OLdJ0qE4KAXX91_2Ds7H%22%7D

**Updated deployment plan:**

1. Set up amazon KMS:

* Create separate keys for each department (Customer Service, Compliance and Auditing, Lending/Finance/Accounting, IT) as well as a separate key for the overall bank system (this is going to be the key for the S3 Bucket that stores information used across departments).  This is a total of 5 Keys.

2. Set up S3 Buckets:

* Create an S3 Bucket for each bank department as well as a general bank-wide S3 Bucket, taking care to enable Server-Side Encryption for each as well as making sure to use the corresponding key (e.g. use the IT department key for the IT department bucket)

3. Set up Amazon Macie:

* Set up and configure Macie such that it monitors all S3 Buckets

4. Set up CloudTrail

* set up and configure CloudTrail for each department.  Because each department has slightly different needs, several CloudTrails are ideal rather than just one.  

5. Set up AWS Audit Manager:
 
* Set up Audit Manager, configuring to audit all S3 Buckets

6. Set up AWS Artifact

* configure artifact, selecting agreements such as SOC 1 and BAA in order to make sure data is properly handled and protected 


