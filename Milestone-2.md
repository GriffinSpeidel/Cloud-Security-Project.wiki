This is a wiki page for milestone 2 for Computer Science 55 - Security and Privacy

---

Originally we made a company wide diagram for this task. Eventually, while working on other parts of the project we decided that we needed to scale down after a few iterations. Below are the different diagrams, with explanations behind their thought processes. 

## First Company Diagram
<img src="https://github.com/user-attachments/assets/dfb115fb-c138-454d-b43b-3217194f8f10" width=55% height=50%> 

This was the first diagram that we made. LockBox was originally supposed to be a company that stored classified information for clients (like government officials). This diagram outlines the roles of 4 departments. The Administrative department, the Software Development department, an Informatics department and a Security Monitoring department.

In this original design, the department roles were as follows:
- **Administrative Department:** In charge of company logistics, interactions with clients, and the duties of a company outside of the product (HR, hiring, etc).
- **Software Development Department:** In charge of upscaling, maintaining and developing the product that houses client information.
- **Informatics Department:** In charge of monitoring information placed in the product, as well as file transfer and encryption and decryption if the client chooses. 
- **Security Monitoring Department:** This department is in charge of monitoring the firewalls, including who is accessing information through the product with the use of an ip/user verification system. (at the time we were very vaguely thinking of using IAM for this).

**The thought process behind this design goes as follows:**

**AWS Key Management to Log into Instances:**
This is where the organization starts by ensuring that only authorized personnel can access their cloud resources (at the client's will), setting the stage for secure operations—establishing trust in who can get into the system.

**Firewall:**
The Firewall is positioned to block unwanted traffic, it acts as the first line of defense, ensuring that only legitimate requests get through. This is essential for preventing external threats from reaching the core of the organization’s infrastructure. We also wanted to have the Firewall return the credentials of any user that decided on accessing the information and having the Security Department monitor the returned information.

**Private Subnet:**
The private subnet is crucial for keeping internal resources shielded from the public internet. By isolating these resources, the organization reduces its exposure to potential attacks, creating a safe space where critical operations can occur without unnecessary risk.

**Informatics Server:**
Dedicated to data analysis and processing, this server likely supports the informatics team in handling large datasets, running queries, and managing information. It’s a specialized tool, tailored to the needs of those focused on turning raw data into actionable insights.

**Software Development Server:**
The software development server serves as the workshop for coders and developers. Whether it’s hosting code repositories or running build pipelines, this is where the creation and testing of software take place—isolated yet integral to the organization’s output.

**Security Monitoring Server:**
This server watches is made specifically for the Security team. It collects logs, detects intrusions, and triggers alerts when something seems off. In many ways, it’s the organization’s digital security guard, keeping watch over everything.

**2nd Firewall:**
Positioned internally, this firewall serves as a gatekeeper for sensitive internal data, reinforcing security where it matters most. It’s a backup layer, protecting the most critical parts of the organization from internal and external threats alike.

**Encrypted Database Instance (RDS):**
By encrypting the database, the organization ensures that its most sensitive data is secure, even if it falls into the wrong hands. This layer of protection guarantees that information is only accessible to those who are meant to see it.

**Encrypted Physical Copy:**
A physical backup is a last line of defense, doubly encrypted—first with the client’s key, then again with the company’s. It’s about ensuring that, even in the worst-case scenario, the organization’s data remains protected.

Again, because of the scope of the project, and the time frame we have, we realized that an implementation of all parts of this company's internals would not be possible. So we decided on hammering down the main product, which is designed to house information of the client, and secure it in transit (more about it in the Repo's README).

## Original Implementation Plan Diagram
![Implementation plan diagram](https://github.com/user-attachments/assets/9e6808c6-bcbd-43bb-aaec-cf72167c78ee)

This is the first implementation of the product LockBox in diagram form, however we quickly realized that this was not specific enough, and did not give much direction to follow. The model of our current implementation plan is similar, but slightly more focused with what needs to be made to meet the deadline. 

**Here’s a breakdown of the components and their roles in this setup:**

**Customer/Client:**
Represents the end-user interacting with the system. They initiate requests or transactions that must be securely processed within the organization's cloud environment. This is also where (depending on computer literacy and level of security they want) where information will be encrypted before even entering the server using our products. 

**Encryption Method/Application:**
This component encrypts data before it’s transmitted or stored. By applying encryption, it ensures that sensitive information remains confidential and intact, safeguarding it from unauthorized access.

**Firewall:**
Mostly the same as the last diagram, as it serves as a protective shield by filtering all incoming and outgoing traffic to the server. It blocks unauthorized access and ensures only legitimate requests are allowed through.

**Server:**
Acts as the central processing unit, handling requests from clients and managing encrypted data. It interacts with other components to enforce security protocols, process data, and respond to requests.

**Query with Token:**
This represents a secure method for validating requests to the server. Using an authentication token, this mechanism ensures that authorized requests are processed, adding another security layer. (security is our number 1 priority)

**Encrypted File:**
The result of the encryption process, this file remains secure whether stored or transmitted. Even if intercepted, the encrypted file protects sensitive data from being accessed by unauthorized parties.

**Request Application:**
Manages and processes requests within the system. This application may handle tasks like decrypting data, verifying tokens, or forwarding requests. It plays a vital role in ensuring operations are executed securely and smoothly.

**Exchange Key:**
This component secures the exchange of encryption keys, which is crucial for establishing encrypted communication channels. It ensures both parties can securely encrypt and decrypt data without compromising the information.

**Third Party:**
Represents any external entity, such as a service provider or partner, that the client is sending information to. The third party may perform specific tasks or add additional layers of security, interacting with the system through securely exchanged keys. Overall this is usually going to be the end destination for information in transit, as the transfer of classified information in this model is still priority for LockBox.


### Our implementation plan at the time looked as follows:

# Cloud Infrastructure Implementation Plan
This plan describes the infrastructure and methodologies involved in the storage and secure transfer of clients' data under our hypothetical model.
## Server
Client data will be held in a secure encrypted server. Data is twice encrypted; once by the client based on their private encryption key, then by a server encryption method that generates a new key each day. Whenever data is in transit, it is further connected by a simple symmetric encryption based on a key generated at the start of communication, like HTTPS.
### Data Encryption
The server receives data that has already been encrypted by the client in their own application, ensuring that only encrypted data is ever transmitted over the internet, and that the company could not access private client information. Once received, the data is encrypted again before entered into storage. Each day, a new key for encryption is generated based on an API pull to randomly iterating data such as population numbers and the number of worldwide google searches performed at the time of generation. Encryption keys would be stored in a completely quarantined location only accessible by physical link into the server algorithms. Upon the generation of a new key, the data is first encrypted with the new key, then decrypted by the old key, and the old key is deleted.
### Firewall
Connections to the server to upload and retrieve data are managed by a firewall that only allows interactions from certified IP addresses. The client sends, along with their data, a certification code that is encrypted using a special client key that the server stores record of for decryption. The client key is only used for certificate encryption; data is encrypted by a key which exists only in the client's records. If the message is coming from a whitelisted IP and sends a valid certificate signed with a registered client key, the operation can be performed.
## Client Applications
Clients will download and run an application that streamlines key management, encryption, and package sending. This enables signing of packets for validation by the server. Customers may pay for a complete package that handles upload, download, and sending operations, or may pay for a simpler version to install on certain machines that only handles some of those operations.
In this plan, we describe a primary client who downloads and uploads files. They wish to share some file with a data recipient application, allowing access to only that file to only that recipient.
### Primary Client Application
Connects to the main server to send an encrypted file. Stores a client key as application data and is loaded with an additional personal encryption key at runtime (never stored). Clients are responsible for managing their own personal encryption keys, but the application offers the functionality to generate one. The application generates the packet with the certificate, encrypted by the client key, and the file, encrypted with the personal encryption key. The packet is sent to the server.
File downloads are performed by sending a request signed by the application certificate, signed by the client key.
In order to privately allow a collaborator access to a file, the primary client generates a shared exchange key. This is sent to the collaborator via secure, validated, encrypted communication. The desired file is uploaded to the server encrypted by the exchange key and marked for access by the collaborator.
### Data Recipient Application
The data recipient can request the file using their own certificate, then decrypt it using the previously shared exchange key.

---
## Final LockBox Implementation Model
![LockBox Diagram (8_17_2024)](https://github.com/user-attachments/assets/3170cfe9-3fc6-417b-8a19-69595e90c501)

This version is specific for the implementation steps in milestone 3 and 4, including the introduction of s3 buckets for storage and KMS for key management. 

The breakdown of the model is as follows:

**Client Server:**
The central hub that coordinates interactions between various components. It manages requests from client applications and handles processing of encryption and decryption tasks.

**Primary Client App:**
This application is used by the primary user to handle their files. It interacts with the encryption and key management systems, ensuring that the client file is securely encrypted before being stored or shared. This is going to be in the form of bash scripts that you can run in the Command terminal. 

**Personal Key:**
A unique key associated with the primary user. This key is used to encrypt the client file, ensuring that only authorized parties can access the contents.

**Client File:**
The file that is being encrypted and managed within the system. Once encrypted by the personal key, so that it becomes secure for storage or transmission.

**S3:**
Amazon S3 serves as the storage location for encrypted files. The primary client app uploads the encrypted file to S3, where it remains until it’s retrieved and decrypted by an authorized party.

**KMS (Key Management Service):**
AWS KMS handles the generation, storage, and management of encryption keys. It interacts with both the client server and the secondary client app to facilitate the secure decryption of files.

**Exchange Key:**
This key is used to decrypt the file for sharing between the primary and secondary client applications. It is a critical component in ensuring that only the intended recipient can access the shared file.

**Secondary Client/Third Party App:**
The application used by the secondary user or recipient. It retrieves the shared file, decrypts it using the exchange key, and accesses the decrypted file.

**Shared File:**
The file that has been shared with the secondary user/third party. After being decrypted by the exchange key, it is ready for use by the secondary client app.

**Decrypted File:**
The final version of the file after decryption. At this stage, it is accessible to the secondary user in its original, unencrypted form.

This is the plan that was used to make the design implementations in milestone 3. 

