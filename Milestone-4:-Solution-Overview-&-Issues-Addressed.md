**This project's security solution addresses several key security concerns that would important for a banking organization:**
 
**1. Data Encryption:** By using S3 bucket encryption with KMS keys, my security solution ensures that data at rest is protected from unauthorized access and tampering.

**2. Access Control:** By implementing IAM policies and bucket policies as well as controlling who has what KMS key, my solution restricts access to sensitive data based on user roles, minimizing the risk of unauthorized access to bank data.

**3. Logging and Monitoring:** By using AWS CloudTrail for tracking and auditing AWS activity, my solution aids in detecting and responding to suspicious behavior within the bank's systems.

**4. Compliance:** By using AWS Artifact, my solution ensures that the banking organization has the necessary agreements and documentation to comply with regulations, which is crucial for industries (like banking) with strict data protection requirements.

**5. Sensitive Data Discovery:** Amazon Macie, although not available in AWS Learner Lab, in a full deployment of this system would help identify and protect sensitive data within the banking organization, addressing data exposure and handling risks.

**6. Assessment and Compliance:** AWS Audit Manager helps in continuous compliance monitoring and evidence collection, ensuring that the banking organization's security controls are effective and up to date.  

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





