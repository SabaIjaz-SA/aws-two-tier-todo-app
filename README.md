# 🌐 Two-Tier Website Deployment on AWS using EC2, RDS, and ALB

---

## 📌 Overview

This project demonstrates the deployment of a **To-Do List web application** using a **two-tier architecture** on AWS.  
The architecture is designed to be **scalable, secure, and highly available** by separating the application layer and the database layer.  

- The **application layer** is hosted on two Amazon EC2 instances running a Node.js application.  
- The **database layer** is powered by Amazon RDS (MySQL), which securely stores application data.  
- An **Application Load Balancer (ALB)** distributes traffic across the EC2 instances, ensuring fault tolerance and reliability.  

This setup follows a classic **two-tier web application model**, widely used in real-world deployments.  

---

## 📑 Table of Contents

- [Overview](#-overview)  
- [Key Features](#-key-features)  
- [AWS Services Used](#-aws-services-used)  
- [Project Workflow](#-project-workflow)  
- [Architecture Diagram](#-architecture-diagram)  
- [Project Explanation and Screenshots](#-project-explanation-and-screenshots)  
- [Learning Outcome](#-learning-outcome)  
- [Credits](#-credits)  
- [License](#-license)

---

## ✅ Key Features

- **Two-tier architecture** with separate application and database layers  
- **High availability** with two EC2 instances behind an ALB  
- **Scalable and secure networking** with Amazon VPC and subnets  
- **Managed database** using Amazon RDS (MySQL)  
- **Traffic distribution** with Application Load Balancer  
- **Controlled access** using IAM roles and Security Groups  

---

## 🛠️ AWS Services Used

| Service                        | Role                                                                 |
|--------------------------------|----------------------------------------------------------------------|
| **Amazon EC2**                 | Hosts the Node.js application across two instances for redundancy    |
| **Amazon RDS (MySQL)**         | Provides a managed relational database for application data          |
| **Application Load Balancer**  | Distributes incoming traffic across EC2 instances for fault tolerance|
| **Amazon VPC**                 | Provides secure networking with isolated subnets                     |
| **IAM Roles & Policies**       | Grants permissions for secure interactions between AWS services      |
| **Security Groups**            | Control inbound/outbound traffic between ALB, EC2, and RDS           |

---

## 🔁 Project Workflow

1. **VPC and Networking Setup**  
   - Created a VPC with public and private subnets, internet gateway, and route tables.  

2. **Database Layer (Amazon RDS)**  
   - Deployed a MySQL RDS instance inside the private subnet to store application data securely.  

3. **Application Layer (Amazon EC2)**  
   - Launched two EC2 instances in the public subnet to host the Node.js application.  

4. **Load Balancer Setup**  
   - Configured an Application Load Balancer to route incoming traffic evenly across both EC2 instances.  

5. **Security Configuration**  
   - Used Security Groups and IAM roles to control traffic flow and secure communications between ALB, EC2, and RDS.  

---

## 🧩 Architecture Diagram

![Architecture](architecture/architecture-diagram.png)

---

## 📸 Project Explanation and Screenshots

Detailed explanations with screenshots can be found in the `/screenshots` folder:

- [VPC Setup](screenshots/vpc-setup.docs)  
- [RDS Database Configuration](screenshots/rds-database-configuration.docs)  
- [EC2 Instance Setup](screenshots/ec2-setup.docs)  
- [ALB Configuration](screenshots/alb-configuration.docs)  

---

## 🧠 Learning Outcome

This project helped me strengthen my knowledge of:  
- Deploying applications using a **two-tier AWS architecture**  
- Configuring **VPC, subnets, and security groups** for secure networking  
- Implementing **high availability with EC2 and ALB**  
- Managing databases using **Amazon RDS**  
- Applying **IAM roles and policies** for secure service communication  

---

## 👩‍💻 Credits

Project based on the course:  
**"5 Intermediate AWS Projects" by Tech With Lucy**  

Implemented and documented by: **Saba Ijaz**  

---

## 📜 License

This project is intended for educational and portfolio purposes.  
The project belongs to **Tech With Lucy**. 