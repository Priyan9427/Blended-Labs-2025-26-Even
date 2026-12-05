# Lab 5 – Build a Database Server (AWS)

## Author

* **Name**: PRIYAN U
* **Register Number**: 212224040254
* **Date of Submission**: 1-12-2026

---

## Objective

The objective of this experiment is to understand how to deploy and configure a database server in AWS. This lab focuses on launching an EC2 instance, installing a database management system (DBMS), configuring basic database settings, creating a sample database, and validating connectivity to the database server.

---

## Prerequisites

* Basic understanding of cloud computing concepts
* AWS account or AWS Academy Lab access
* An existing VPC and EC2 knowledge (from previous labs)
* Basic knowledge of Linux commands and SQL

---

## Tools Used

* AWS Management Console
* Amazon EC2
* Security Groups
* SSH Client (Terminal / PuTTY)
* MySQL / MariaDB / PostgreSQL (any one)

---

## Tasks Performed

### Task 1: Launch EC2 Instance for Database Server

Launch a new EC2 instance using Amazon Linux 2 AMI. Select an appropriate instance type and configure key pair and security group.

---

### Task 2: Configure Security Group for Database Access

Modify the security group to allow:

* SSH (Port 22) for remote access
* Database port (e.g., MySQL – 3306 or PostgreSQL – 5432)

---

### Task 3: Connect to EC2 Instance

Connect to the EC2 instance using SSH from your local machine.

---

### Task 4: Install Database Server

Install a database server software such as MySQL, MariaDB, or PostgreSQL on the EC2 instance using package manager commands.

---

### Task 5: Start and Configure Database Service

Start the database service and configure basic settings such as root password and user privileges.

---

### Task 6: Create a Sample Database

Create a sample database and a table inside it. Insert a few records into the table.

---

### Task 7: Test Database Connectivity

Test the database server by connecting to it locally or remotely and performing basic SQL queries.

---

## Workflow (Student Explanation)

1. Create `DB Security Group` in `Lab VPC` allowing MySQL/Aurora port `3306` from `Web Security Group`.
2. Create `DB-Subnet-Group` in `Lab VPC` across `us-east-1a` and `us-east-1b` using subnets `10.0.1.0/24` and `10.0.3.0/24`.
3. Launch Multi-AZ MySQL DB instance `lab-db` (`db.t3.micro`, 20 GiB General Purpose SSD, master user `main`, password `lab-password`, initial DB `lab`) in `Lab VPC` with `DB Security Group` (`default` deselected), `DB-Subnet-Group`, and Enhanced monitoring, automatic backups, and encryption disabled.
4. Copy the `lab-db` endpoint once status reaches `Modifying` or `Available`, open `http://<WebServer-IP>/` -> **RDS**, and submit the endpoint, database `lab`, username `main`, and password `lab-password`.
5. Add, edit, and delete a test contact in the Address Book app to verify persistence, then submit in Vocareum and end the lab after grading.

---

## Output Screenshots 

### Screenshot 1: EC2 Instance for Database Server
<img width="1257" height="552" alt="715226025-7b7feb71-1ad2-4d34-a029-12e397b4013a" src="https://github.com/user-attachments/assets/d4a7c6df-39f9-47f2-86f8-3de4a8102cb7" />


---

### Screenshot 2: Database Service Running
<img width="1262" height="557" alt="715226213-3c96d7e2-cb46-4957-bacb-891c93075f40" src="https://github.com/user-attachments/assets/39de9b5a-87e3-4320-9fcb-c4a347367dda" />
<img width="1915" height="907" alt="715224624-93b23f30-d310-4853-9bae-6e763dcc384e" src="https://github.com/user-attachments/assets/4de8ce19-a887-4421-bf5b-a427fa7c2d31" />


---

### Screenshot 3: Sample Database and Table
<img width="1130" height="590" alt="715226472-d2eb946f-49fb-43ac-90fa-427924479357" src="https://github.com/user-attachments/assets/9d7e9474-7413-45f7-a785-15a39b40df4f" />
<img width="1919" height="1079" alt="cc3" src="https://github.com/user-attachments/assets/98081297-eeb5-4ebc-82cf-0814f73070f5" />


---

## Result

This experiment demonstrated how to build a database server in AWS using an EC2 instance. By installing and configuring a DBMS, creating a sample database, and testing connectivity, the fundamentals of hosting and managing a cloud-based database server were underst
