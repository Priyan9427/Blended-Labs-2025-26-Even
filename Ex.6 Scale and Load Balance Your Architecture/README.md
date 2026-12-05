# Lab 6 – Scale and Load Balance Your Architecture

## Title

Scale and Load Balance Your Architecture

Author : PRIYAN U   
Reg no : 212224040254   
Date :5-12-2026

---

## Objective

The objective of this lab is to understand how to design a scalable and highly available architecture on AWS using Auto Scaling and Elastic Load Balancing. This experiment focuses on distributing incoming traffic across multiple EC2 instances, automatically scaling resources based on demand, and validating fault tolerance.

---

## Prerequisites

* Basic knowledge of Amazon EC2 and VPC
* Completion of previous labs (IAM, EC2, EBS, Database Server)
* AWS Academy Lab access
* Stable internet connection

---

## Tools Used

* AWS Management Console
* Amazon EC2
* Elastic Load Balancer (ELB / ALB)
* Auto Scaling Groups (ASG)
* Amazon CloudWatch

---

## Tasks Performed

### Task 1: Review Existing Architecture

Students review the existing EC2-based application architecture created in previous experiments.

### Task 2: Create a Launch Template

Students create a launch template that defines the EC2 instance configuration including AMI, instance type, security group, and user data.

### Task 3: Create an Auto Scaling Group

Students create an Auto Scaling Group using the launch template and configure minimum, maximum, and desired instance capacity.

### Task 4: Configure an Application Load Balancer

Students create an Application Load Balancer and configure target groups for routing traffic to EC2 instances.

### Task 5: Register Auto Scaling Group with Load Balancer

Students attach the Auto Scaling Group to the target group of the load balancer.

### Task 6: Configure Scaling Policies

Students configure scaling policies based on CPU utilization using Amazon CloudWatch alarms.

### Task 7: Test Load Balancing and Scaling

Students test the setup by generating traffic and observing automatic scaling and load distribution.

---

## Workflow (To be filled by Student)

1. **Create AMI:** Select Web Server 1 and create an AMI named `WebServerAMI`.

2. **Create Load Balancer:** Create target group `LabGroup` and Application Load Balancer `LabELB` using both public subnets.

3. **Configure Auto Scaling:** Create launch template `LabConfig` and Auto Scaling group with 2 minimum, 2 desired and 6 maximum instances.

4. **Test Load Balancing:** Verify instance health, access the application using the Load Balancer DNS and test Auto Scaling using CloudWatch Load Test.

5. **Complete the Lab:** Terminate Web Server 1, submit the lab and check the grades.

---

## Output Screenshots 

<img width="1919" height="940" alt="AUTOSCALING" src="https://github.com/user-attachments/assets/d5233171-4fa4-4a54-a982-958f44ccb0c3" />
<img width="1919" height="942" alt="CC6" src="https://github.com/user-attachments/assets/cf198fbb-153a-402f-aff9-57b5b0b49955" />
<img width="1919" height="944" alt="LOAD BALANCERS" src="https://github.com/user-attachments/assets/07a742c6-9d66-456b-bf19-f0db0caba98e" />
<img width="1915" height="946" alt="CC6C" src="https://github.com/user-attachments/assets/75692c00-a013-4430-811a-27c129369de6" />
<img width="1919" height="942" alt="TARGET GRP" src="https://github.com/user-attachments/assets/8f15c01c-ace2-414c-84b4-9b66996a9c6a" />
<img width="1218" height="1019" alt="LOAD" src="https://github.com/user-attachments/assets/bdc17653-93bb-4db0-9fc2-8ee29cb4b057" />


---


## Result

This experiment demonstrated how to build a scalable and fault-tolerant cloud architecture using Auto Scaling Groups and Elastic Load Balancing. The system automatically adjusted resources based on workload and ensured continuous service availability by distributing traffic across multiple instances.
