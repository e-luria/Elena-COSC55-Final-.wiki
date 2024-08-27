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
set up and configure CloudTrail for each department. Because each department has slightly different needs, several CloudTrails are ideal rather than just one.

**Set up AWS Artifact**
configure artifact, selecting agreements such as SOC 1 and BAA in order to make sure data is properly handled and protected


**Setting up Amazon Macie:**

**Setting up AWS Audit Manager:**