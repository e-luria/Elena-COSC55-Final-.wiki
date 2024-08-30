**This project's security solution addresses several key security concerns that would important for any banking organization:**

**1. Ensuring Data Security:** By using S3 bucket encryption with KMS keys, my security solution ensures that data at rest is protected from unauthorized access and tampering.

**2. Configuring and Enforcing Access Control:** By implementing IAM policies and bucket policies as well as controlling who has what KMS key, my solution restricts access to sensitive data based on user roles, minimizing the risk of unauthorized access to bank data.

**3. Logging and Monitoring Suspicious and Noncompliant Behavior:** By using AWS CloudTrail for tracking and auditing AWS activity, my solution aids in detecting and responding to suspicious behavior within the bank's systems.

**4. Complying with Rules, Regulations, and Industry Standards:** By using AWS Artifact, my solution ensures that the banking organization has the necessary agreements and documentation to comply with regulations, which is crucial for industries (like banking) with strict data protection requirements.

**5. Managing Sensitive Data:** Amazon Macie, although not available in AWS Learner Lab, in a full deployment of this system would help identify and protect sensitive data within the banking organization, addressing data exposure and handling risks.

**6. Maintaining Security Assessment and Compliance:** AWS Audit Manager helps in continuous compliance monitoring and evidence collection, ensuring that the banking organization's security controls are effective and up to date.  

Overall, this cloud security setup is designed to protect data integrity, ensure regulatory compliance, and monitor for potential security threats. 

**Security Solution Overview:**

This security solution was designed for a banking organization made up of roughly 30-80 employees and 4 departments, as listed below:
* Customer Service
* IT and Systems
* Lending, Finance, and Accounting
* Auditing and Compliance

This solution makes use of several AWS services, including AWS Identity and Access Management (IAM), AWS Key Management Service (KMS), AWS Audit Manager, Amazon CloudTrail, Amazon S3, Amazon Macie, and AWS Artifact.  

Resources are set up roughly as shown in the model below: 
<img width="616" alt="Screenshot 2024-08-26 at 2 26 22 PM" src="https://github.com/user-attachments/assets/7acb188c-18c2-496b-9108-c602513cfae0">

Please note that AWS IAM is not shown in this model but the role of IAM will be properly explained (and thus this is a non-issue).

This cloud security solution makes use of 5 Amazon S3 buckets, one per department as well as one bucket for overall bank usage.  Each bucket is set up such that data is encrypted on the server-side using a bucket/department-specific key (e.g. the IT department bucket uses a specific IT department key, the customer service department bucket uses a specific customer service department key, etc.)

Each S3 bucket has a separate CloudTrail set up to log activities relating to the bucket's department/division of the bank.  These CloudTrails log management and data-related events, which helps with both auditing and identifying suspicious activity.  The S3 buckets set up are only accessible to certain IAM users and identities, which are created for the different types of employees at the bank.  More specific details on this will be covered on the solution documentation page, but essentially, only those who need access to a given bucket and key have access, with information being shared on more of a need-to-know, least-privilege basis.  This helps minimize risk and consequences of a potential data breech, whether it be purposeful or accidental.  

This solution makes use of Amazon Macie, which is a machine-learning system that identifies where sensitive data is stored in the banking system's S3 buckets.  This helps employees and bank management know if sensitive information is where it is supposed to be as well as if it is being stored properly.  

In order to help further with auditing, in addition to CloudTrails, the banking organization uses Audit manager, which automatically parses through organization S3 buckets to collect evidence and produce reports on whether or not data is being stored and handled properly.  This is key for the internal auditing and compliance department of the bank as well as the organization as a whole.  In order to further aid in compliance with regulatory standards for data handling, this solution makes use of AWS Artifact, which facilitates access to documentations that detail AWS's compliance with certain standards and regulations such that the banking organization can have documentation to prove that it complies with certain standards that are enforced by AWS internal practices (which are maintained on their end).  

**Use cases/scenarios:**

1. A banking organization needs to ensure that financial and personal data is securely stored and transmitted 
* This system would accomplish this by encrypting data at rest using AWS KMS and S3 SSE, which protects against unauthorized access and data breaches.

2. A bank needs to manage access to data and resources based on user roles and departmental needs
* In this case, the bank's usage of IAM roles and policies to restrict access to S3 buckets, KMS keys, and other resources would ensure that only authorized personnel can access or modify sensitive information.

3. A bank needs to make sure that the systems meet regulatory requirements and thus must maintain comprehensive records for audits 
* By using AWS CloudTrail to log and monitor API activities, implementing AWS Artifact to access compliance reports and agreements, configuring Amazon Macie for data classification and protection, and using AWS Audit Manager to continuously assess compliance, this solution thoroughly addresses this need.  

4. A bank needs to detect and respond to potential security incidents or data breaches
* By configuring CloudTrail and Macie to monitor for unusual activity or sensitive data exposure and send alerts if detected, the bank can address detected issues promptly

5. A bank must monitor system performance, usage, and compliance status
* This solution allows the bank to easily do this using CloudTrail logs, Audit Manager reports, and Macie findings to regularly and easily assess security and compliance.  



