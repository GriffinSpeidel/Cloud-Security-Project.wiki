This is the wiki page for Milestone 4 of Computer Science 55 - Security and Privacy

---

# Task 1: Cloud Security Solution

## Project Overview

In this product, we model functionality of a hypothetical secure file storage and sharing system called LockBox. We utilize Amazon Web Service functionality and bash scripting to automate this procedure for a client. Using our product, clients can upload and download files, as well as securely share them with collaborators. While in storage, files are encrypted by AWS. In upload/download, files are encrypted by the SSH protocol, and when sharing a file it is encrypted by the HTTPS protocol. The user is responsible for utilizing any client-side encryption methods that they may wish to employ.

## Development Log

Information regarding the creation of the cloud computing environment can be found in the tab for Milestone 3.

Developing the procedure for file upload and download required utilizing bash scripts to automate calls to the AWS Command Line Interface. We model functionality of the LockBox system using an AWS EC2 instance running Ubuntu. To set up the command line interface on the instance, we followed guidelines from [this resource](https://www.geeksforgeeks.org/how-to-install-aws-cli-on-ubuntu/#), although we used snap rather than apt-get to install the package.

After enabling the CLI, we did testing of a variety of S3 functions based on the environment set up in Milestone 4.

Once the functionality of the CLI was verified, we began to automate the process using three bash scripts: one to upload a file, one to download a file, and one to generate a link for sharing a file. This was done using prior knowledge of the bash language from previous coursework. We referenced [this resource](https://docs.aws.amazon.com/cli/latest/reference/s3/presign.html) to learn how to generate presigned links for file sharing.

The three bash scripts tie together each element of the project: the EC2 instances, the command line interface credentials, the S3 buckets encrypted by a KMS key, and multiple users sharing files.

## Technical Documentation

Please refer to Milestone 3 for information about AWS product functionality. Please note that each of the below code snippets depend on the presence of correct AWS CLI credentials.

The code within the bash script for uploading a file can be seen here:

![image](https://github.com/user-attachments/assets/389c434e-bcfa-4292-9686-4c8bc9311579)

This code validates the number of arguments passed at the command line, and informs the user of proper usage if that number is not correct. If the number of arguments is correct, it makes a call to the AWS CLI based on the information given to the user about the file and location. Under our model, the folder within the S3 bucket represents the user making the request.

The following image shows the code for the download script:

![image](https://github.com/user-attachments/assets/ef957dd1-58d9-4ba2-85d1-1b8024501d32)

The functionality is much the same as for uploading, but downloads the file instead.

The following image shows the code for the link generation script:

![image](https://github.com/user-attachments/assets/cb6d8cac-59f3-4e80-a2d7-4c2a0029c8c5)

This script uses the presign command to attempt to generate a link for the indicated file, if it exists. This URL is generated using an algorithm based on the security credentials of the user. Technical information was referenced from [this resource](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html). Download links are valid for one hour.

# Task 2: Project Site Finalization

Please explore the repository wiki to view information on each milestone and refer to the project summary below for a description of the final product and usage guidelines.

## Project Summary

### Final Product

In our modeled security service, the user can run our bash scripts to upload, download, and share files with limited technical knowledge. Under full implementation in a polished product, the bash scripts would be wrapped in a clear and concise user interface. In the scope of this project the collection of bash scripts represents this functionality.

### Usage Guide and Demonstration

Note that utilizing this product requires valid AWS CLI credentials. All that is necessary to begin is an S3 bucket with KMS encryption set up as detailed in Milestone 3 with a folder for each intended user. The bash scripts can be found under the code directory in this repository.

The following screenshot shows the bucket with a folder for myself and a test folder that was used in the process of development.

![image](https://github.com/user-attachments/assets/242df26e-6053-40d4-90ef-19a9522014b5)

The following screenshot shows the Ubuntu instance user directory with the bash scripts and some testing files.

![image](https://github.com/user-attachments/assets/21469a36-d1b8-4f24-8784-71d1aea9830a)

Running each bash script without parameters informs the user of their proper usage.

![image](https://github.com/user-attachments/assets/952226ed-44ab-4fb4-b173-785dd4cacabd)

#### Upload File

After running the upload command with a test file for the username I selected for myself (GriffinSpeidel), the file appears in the S3 bucket.

![image](https://github.com/user-attachments/assets/b70a193c-0890-45b4-803b-8e26a4313a54)

![image](https://github.com/user-attachments/assets/daab8fd1-6be8-4fcf-b705-eb86a7979a6f)

#### Download File

I created and uploaded a new file to the bucket, then deleted it from the Ubuntu instance. Then, I downloaded it with the download script.

![image](https://github.com/user-attachments/assets/59bef95d-e25e-471b-b3be-f0d2fd31e0cd)

![image](https://github.com/user-attachments/assets/0c898040-6edd-4853-a2d0-9fdf193a5d60)

#### Share File

I then ran the share script to generate a link to the download demonstration file in the S3 bucket.

![image](https://github.com/user-attachments/assets/6fcadee3-5cf5-4762-be38-bee95364acf6)

This link can be accessed in a web browser or by otherwise making an HTTP GET request to view the contents.

![image](https://github.com/user-attachments/assets/8ee19bae-003a-488d-b583-f795cece640c)
