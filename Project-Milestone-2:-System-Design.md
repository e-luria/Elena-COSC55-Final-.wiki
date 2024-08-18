**Organization**: A bank with roughly 30-80 employees

**The following six departments at the bank will make use of Key Management Services and systems:**

**1. Customer Service**: Handles inquiries, resolves issues, does customer support, etc. (self explanatory).  AWS Key Management Service would be used to protect customer data/personal information and communication channels between the bank and customers.

**2. Lending and Credit**: Lending and Credit: Manages loan applications, credit assessments, and risk evaluation for loans.  Would use AWS KMS to secure personal and financial information related to loan applications and credit assessments.

**3. Finance and Accounting**:  Oversees financial reporting, budgeting, and accounting functions, assuring accuracy and compliance with regulations.  KMS would help ensure that encryption keys are properly managed and that data integrity is maintained when handling financial transactions, managing/keeping records, and handling sensitive financial data.

**4. Compliance and Risk Management**: Ensures adherence to banking regulations and policies, and manages risk assessment/mitigation strategies.  Compliance requirements often mandate data encryption to protect sensitive information so AWS KMS helps meet these standard by providing key management and audit trails 

**5. IT and Systems**: Maintains and supports banking technology, including software systems, cybersecurity, and IT infrastructure.  AWS KMS would help this department manage encryption keys across various applications and systems, keeping sensitive data securely encrypted and protected.

**6. Internal Auditing**: Conducts internal reviews and audits to assess the effectiveness of controls and identify areas for improvement.  AWS KMS provides detailed logs and access controls which can help internal auditors verify that data encryption practices are in place and properly managed.  

**This organization would make use of the following resources that pertain to key management:**

**AWS Key Management Service (KMS):** Centralized service for creating, managing, and controlling cryptographic keys used for data encryption. Essential for secure data storage and transactions across departments.

**AWS CloudHSM:** A hardware security module (HSM) service that provides secure key storage and management, offering enhanced security for cryptographic operations.

**AWS Secrets Manager:** Manages and retrieves database credentials, API keys, and other secrets needed by applications and services. Useful for securely storing sensitive information and integrating it into applications.

**AWS Identity and Access Management (IAM):** Controls user access to AWS resources, including key management services. Essential for defining permissions and managing access to encryption keys.

**AWS CloudTrail:** Provides detailed logs of API calls and changes made to AWS resources. Useful for auditing and monitoring access to key management operations.

**AWS Config:** Tracks changes to AWS resources and their configurations, including key management settings. Helps ensure compliance and governance by auditing key usage and configurations.

**Amazon S3 (with Server-Side Encryption):** Storage service with options for server-side encryption using AWS KMS or S3-managed keys, useful for storing encrypted customer and financial data.

**Amazon RDS (with Encryption at Rest):** Relational database service that supports encryption at rest using AWS KMS, securing data in databases used for customer service, lending, and credit operations.

**AWS Lambda (with Encryption):** Serverless computing service where functions can securely handle encrypted data and manage encryption keys using AWS KMS.

**AWS Shield:** Provides protection against Distributed Denial of Service (DDoS) attacks. While not directly related to key management, it ensures the availability of key management services by protecting against attacks.

**System diagram:**
<img width="788" alt="Screenshot 2024-08-18 at 3 14 27 PM" src="https://github.com/user-attachments/assets/e65961e2-b476-43cf-a7a5-319bd68a9d06">

**Link to system diagram:**
https://app.diagrams.net/#G10dqmNP1ICqDBBq7rLxLZC7bClJBiPiNq#%7B%22pageId%22%3A%22cVaMVKrlNGXcCnlQiLys%22%7D








