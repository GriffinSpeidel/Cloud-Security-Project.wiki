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

## Original Implementation Plan Diagram
![Implementation plan diagram](https://github.com/user-attachments/assets/9e6808c6-bcbd-43bb-aaec-cf72167c78ee)

