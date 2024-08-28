**System Deployment:** The deployment of this system follows the plan and system model covered in milestone 2.  Please note that the system model and deployment plan has been updated from milestone 2 and the new model and deployment plan can be read and observed [here](https://github.com/e-luria/Elena-COSC55-Final-/wiki/Project-scaling:-Milestone-2-Re%E2%80%90write)

**Setting up amazon KMS- creating department keys:**

Setting up general interdepartmental bank key:

<img width="941" alt="Screenshot 2024-08-27 at 5 33 38 PM" src="https://github.com/user-attachments/assets/cceb2c97-cd9d-4d5f-a8fb-fb794bf3e86c">

Setting up Customer Service key:

<img width="865" alt="Screenshot 2024-08-27 at 5 38 18 PM" src="https://github.com/user-attachments/assets/28f2cfc7-5ac2-4d40-af1d-bfaf679a6cde">


Setting up Compliance and Auditing key:

<img width="956" alt="Screenshot 2024-08-27 at 5 36 35 PM" src="https://github.com/user-attachments/assets/83caba62-cdac-4b97-8097-d8bb91040271">

Setting up IT key:

<img width="849" alt="Screenshot 2024-08-27 at 5 38 40 PM" src="https://github.com/user-attachments/assets/9dfe9f32-1a66-4c66-b146-971a3c11b4c9">

Setting up Lending, Finance, and Accounting key:

<img width="1336" alt="Screenshot 2024-08-27 at 5 39 52 PM" src="https://github.com/user-attachments/assets/ae557514-820b-46ec-8dae-f0f274203217">


**Set up S3 Buckets- creating department S3 Buckets:**

General bank bucket: 

<img width="742" alt="Screenshot 2024-08-27 at 5 52 08 PM" src="https://github.com/user-attachments/assets/9b565220-0cb8-42a2-a420-dde4a4945aef">

Customer service bucket:

<img width="748" alt="Screenshot 2024-08-27 at 5 52 29 PM" src="https://github.com/user-attachments/assets/24c29cbc-18f1-43e1-a83c-7ad2573e97e4">

Compliance and auditing bucket:

<img width="717" alt="Screenshot 2024-08-27 at 5 53 47 PM" src="https://github.com/user-attachments/assets/ec076992-7966-4d15-9fc7-d22b074a778a">

IT bucket: 

<img width="750" alt="Screenshot 2024-08-27 at 5 52 47 PM" src="https://github.com/user-attachments/assets/f2c24365-1ed7-4f91-8a4b-1408b61f5733">

Setting up Lending, Finance, and Accounting bucket:

<img width="721" alt="Screenshot 2024-08-27 at 5 55 11 PM" src="https://github.com/user-attachments/assets/89fab663-97ed-4bce-b3bf-6d576f849bbb">

**Set up CloudTrail**

Setting up and configuring CloudTrail for each department. Because each department has slightly different needs, several CloudTrails are ideal rather than just one.

Setting up General Bank CloudTrail:

<img width="1278" alt="Screenshot 2024-08-28 at 7 02 41 PM" src="https://github.com/user-attachments/assets/6d18c72a-10c5-4b96-8559-6f601a52f240">

Setting up Customer Service CloudTrail:

<img width="1125" alt="Screenshot 2024-08-28 at 7 03 23 PM" src="https://github.com/user-attachments/assets/1e3652c9-e5f5-445f-92ac-604e669e4dab">

Setting up Compliance and Auditing CloudTrail: 

<img width="1126" alt="Screenshot 2024-08-28 at 7 04 09 PM" src="https://github.com/user-attachments/assets/ac470f21-1478-4c7d-858b-3e9a156b92eb">

Setting up IT CloudTrail:

<img width="1245" alt="Screenshot 2024-08-28 at 7 04 51 PM" src="https://github.com/user-attachments/assets/87b188b7-d29f-42db-8d91-ca175a273a40">

Next, I would set up Lending, Finance, and Accounting CloudTrail.  This would be performed the exact same way as for the other CloudTrails, however, AWS learner lab allows a maximum of five CloudTrails.  Thus, I was not able to set this one up. (Just use your imagination). 

**Set up AWS Artifact**
Configuring agreements such that the banking organization must properly handle personal and sensitive data: 

Below shows that AWS Business Associate Addendum agreement was accepted in AWS Artifact:
<img width="1414" alt="Screenshot 2024-08-28 at 7 11 02 PM" src="https://github.com/user-attachments/assets/d1da2649-ee34-43f2-b7a8-2f67b30d0ad2">
By agreeing to this, this agreement essentially binds the bank organization to upholding regulations that have to do with managing personal information of customers (think of it as similar to doctors not violating HIPPA)

SOC 1 is by default accepted throughout AWS, and the report from AWS can be downloaded and viewed in artifact (but needs no configuring): 

<img width="429" alt="Screenshot 2024-08-28 at 7 16 03 PM" src="https://github.com/user-attachments/assets/a5c56f50-4e82-42e4-91c6-2173147f1dab">


**Setting up Amazon Macie:**

**Setting up AWS Audit Manager:**