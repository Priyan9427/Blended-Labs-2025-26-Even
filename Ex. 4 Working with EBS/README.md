# Lab 4 – Working with Amazon Elastic Block Store (EBS)

## Author

* **Name**: PRIYAN U
* **Register Number**: 212224040254
* **Date of Submission**: 31-11-2026

---

## Objective

The objective of this experiment is to understand how Amazon Elastic Block Store (EBS) provides persistent block-level storage for EC2 instances. This lab focuses on creating and attaching an EBS volume, formatting and mounting it on an EC2 instance, storing data, and verifying data persistence after instance reboot.

---

## Prerequisites

* Basic understanding of cloud computing concepts
* AWS account or AWS Academy Lab access
* An existing EC2 instance (Amazon Linux 2 preferred)
* Basic knowledge of Linux commands

---

## Tools Used

* AWS Management Console
* Amazon EC2
* Amazon EBS
* SSH Client (Terminal / PuTTY)

---

## Tasks Performed

### Task 1: Explore Amazon EBS

Explore the Amazon EBS service through the EC2 dashboard. Observe different volume types such as General Purpose SSD (gp2/gp3), Provisioned IOPS SSD, Throughput Optimized HDD, and Cold HDD.

---

### Task 2: Create an EBS Volume

Create a new EBS volume in the same Availability Zone as the EC2 instance. Choose an appropriate size and volume type.

---

### Task 3: Attach EBS Volume to EC2 Instance

Attach the created EBS volume to the running EC2 instance as an additional block device.

---

### Task 4: Format the EBS Volume

Connect to the EC2 instance using SSH and format the attached volume with a file system (for example, ext4).

---

### Task 5: Mount the EBS Volume

Mount the formatted volume to a directory in the EC2 instance (for example, /data or /mnt/ebs).

---

### Task 6: Store Data in EBS Volume

Create files and directories inside the mounted EBS volume and store sample data.

---

### Task 7: Verify Data Persistence

Reboot the EC2 instance and verify that the data stored in the EBS volume is still available after reboot.

---

## Workflow (Student Explanation)

(Write the steps you followed in your own words)

1. Attach the created EBS volume to the running EC2 instance in the same Availability Zone as an additional block device.
2. Connect to the EC2 instance via SSH and format the attached EBS volume with a file system such as `ext4`.
3. Mount the formatted EBS volume to a directory on the instance, such as `/data` or `/mnt/ebs`.
4. Create directories and files inside the mounted directory and write sample data to them.
5. Reboot the EC2 instance and verify that the stored data remains intact on the mounted volume.

---

## Output Screenshots (Attach 3)

### Screenshot 1: EBS Volume Created
<img width="1919" height="910" alt="715250873-42de36af-f018-4883-8233-58e986da618c" src="https://github.com/user-attachments/assets/a3688201-1270-49e1-899d-48fc56dd1778" />


---

### Screenshot 2: EBS Volume Attached to EC2
<img width="1919" height="910" alt="715251119-8bfeeb16-04fc-4a77-91eb-5bcc000f971a" src="https://github.com/user-attachments/assets/b829a170-016a-4189-b115-875eae896fd6" />
<img width="1917" height="948" alt="715252815-cc75f0d2-f681-4913-b337-c4330909a5fd" src="https://github.com/user-attachments/assets/224eed64-9798-42f7-9ca7-3f253a333f89" />
<img width="1910" height="945" alt="715251454-5f401212-d851-4299-b926-db354c43c71a" src="https://github.com/user-attachments/assets/4b43a519-238c-4734-ae98-9205549420e7" />


---

### Screenshot 3: Mounted Volume with Data
<img width="1919" height="848" alt="715252224-d2382d3e-5024-46eb-a89a-0cc58da58d28" src="https://github.com/user-attachments/assets/20c6968f-e2b9-4bd7-9a58-b69c8dfc19c8" />
<img width="1915" height="961" alt="715252059-20441d76-d767-4361-a671-ca3543084df5" src="https://github.com/user-attachments/assets/90319caa-88a5-473a-97b7-c09d25a3be00" />


---

## Result / Conclusion

This experiment demonstrated how Amazon EBS provides persistent storage for EC2 instances. By creating, attaching, formatting, and mounting an EBS volume, and by verifying data after reboot, the concept of durable block storage in the cloud was clearly understood.
