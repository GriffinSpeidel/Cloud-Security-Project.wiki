This is the wiki page for milestone 3 of Computer Science 55 - Security and Privacy

---

To reiterate, this is the model we used for our implementation:

![LockBox Diagram (8_17_2024)](https://github.com/user-attachments/assets/fc7bf980-5882-4b90-b14d-559e310fb783)

# Task 1: Deployment Steps:

### Screenshot of the security group client:
![security_group_client](https://github.com/user-attachments/assets/3a993a95-41a2-46e3-9cad-d210abee53ce)

Server instances for the project require a security group that allows SSH access, so we created one security group to apply to all instances. This will also make it easier to make changes to every instance all at once.

### Screenshot of the instance list:

![image](https://github.com/user-attachments/assets/e840feaf-9dab-4dd9-8840-349fa5086ad4)

![image](https://github.com/user-attachments/assets/ddd07e3c-45af-4275-84be-2af02178d2e1)

![instance_list](https://github.com/user-attachments/assets/8ba0f71c-053e-48b9-8924-3263ddef21c8)

The basic Ubuntu instance template was used, making sure to specify the security group that we previously created.

### Screenshot of the security group control:
![security_group_control](https://github.com/user-attachments/assets/aa8a3197-85e0-4621-9072-df8e3769b7d5) 

This screenshot shows the selected security group applied to an instance.
### Screenshot of the key:
![lockbox_key](https://github.com/user-attachments/assets/d352ad58-2d39-4ede-8669-252d0ac567ad)

A basic symmetric key was created for encryption of the S3 bucket. The result is shown above.
### Screenshot of the s3 bucket:
![lockbox_bucket](https://github.com/user-attachments/assets/84536439-0121-4781-a926-8fc8ec34f21d)

A standard S3 bucket with KMS encryption was created using the key detailed above. The result is shown in this screenshot.

# Task 2: Functionality Test #
## SSH Tests ##
### Control Server ###
![image](https://github.com/user-attachments/assets/d89eb03e-46ff-4362-954d-e04ae55da213)

This image shows successful SSH into the control server.
### Primary Client ###
![image](https://github.com/user-attachments/assets/6979edd3-6791-4a96-ab7e-4a701953b9ff)

This image shows successful SSH into the primary client server.
### Secondary Client ###
![image](https://github.com/user-attachments/assets/ba5019db-eda4-492f-b842-0eeaaf2ec2b4)

This image shows successful SSH into the secondary client server.
## KMS Test ##
### Creation of Key ###
![image](https://github.com/user-attachments/assets/dcdeb92e-e66c-48c3-bf2a-dec8e5d53ac6)

This image shows the key that encrypts the S3 bucket.
![image](https://github.com/user-attachments/assets/30cd2790-7ed4-41d3-aad4-fc5ccb3a9100)

This image shows that the indicated key has been applied to the S3 bucket.
## S3 Test ##
### Upload Test File ###
![image](https://github.com/user-attachments/assets/30c5ef39-8ce8-41a0-bec3-c715dec4b58e)

The above image shows a test file (the implementation markdown for this project) uploaded to an S3 bucket.

---

# Implementation steps (written):

**Security Group Configuration:**
We began by creating a security group that would allow SSH access to all server instances. This group applied uniformly across the infrastructure, ensuring that changes could be managed centrally. The screenshot of the security group client illustrates this setup.

**Instance Deployment:**
Next, we deployed instances using a basic Ubuntu template. Each instance was linked to the previously created security group. The images provided show the instance list and how the security group was applied to ensure consistent access and security.

**Key Management:**
We created a symmetric key for encrypting data stored in the S3 bucket. This key was essential for maintaining data security within our cloud environment.

**S3 Bucket Configuration:**
Using the symmetric key generated earlier, we configured an S3 bucket with KMS encryption. This step ensured that all data stored in the bucket remained secure and inaccessible to unauthorized parties.

**Functionality Testing:**

**SSH Tests:**
We conducted SSH tests to confirm access to various servers within the environment. Successful SSH connections were established with the control server, primary client server, and secondary client server, as shown in the respective screenshots.

**KMS Test:**
The KMS functionality was tested by creating and applying the encryption key to the S3 bucket. This process ensured that data within the bucket was properly encrypted. Screenshots demonstrate the creation of the key and its application to the S3 bucket.

**S3 Test:**
Finally, we uploaded a test file (the implementation markdown) to the S3 bucket. This test verified that the bucket was functioning as intended and that data could be securely stored and accessed. The uploaded file is shown in the final screenshot.



















































































