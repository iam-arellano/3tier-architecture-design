# 🏗️ AWS 3-Tier Architecture Design

This is my self-designed **AWS 3-Tier Architecture** — created for learning and practice.  
It follows best practices for **security**, **scalability**, and **high availability** in a **multi-region setup**.

---

## 🌍 Architecture Overview

### **Region 1 (us-east-1)**
- **Presentation Tier**
  - Route 53 (DNS)
  - WAF (Web Application Firewall)
  - Application Load Balancer (ALB)

- **Application Tier**
  - EC2 Auto Scaling Group (Private Subnets)
  - Security Groups and IAM Roles for access control

- **Data Tier**
  - RDS Primary Database
  - S3 Bucket (Main storage)

---

### **Region 2 (us-east-2)**
- RDS Read Replica (**Asynchronous Cross-Region Replication**)
- S3 Cross-Region Replication for backup
- Disaster Recovery setup for failover

---

## 🔐 Key Features
✅ Multi-Region (us-east-1 and us-east-2)  
✅ 3-Tier Design (Presentation / Application / Data)  
✅ Public and Private Subnet Isolation  
✅ WAF and NAT Gateway for security  
✅ Auto Scaling for Application Tier  
✅ Cross-Region Database and S3 Replication  
✅ High Availability and Disaster Recovery Ready  

---

## 🧠 Purpose
This project is part of my **DevOps and Cloud Engineering learning journey**.  
I created this design to understand how large-scale systems are built in AWS using 3-Tier Architecture and best practices.

---

## 🖼️ Diagram
![AWS 3-Tier Architecture](./aws-3tier-architecture.png)

---

## 🧩 Tools Used
- **AWS VPC**
- **Route 53**
- **WAF**
- **ALB**
- **EC2**
- **RDS (MySQL/PostgreSQL)**
- **S3**
- **IAM**
- **Security Groups**

---

## 🚀 Future Improvements
- Add **CI/CD pipeline** using GitHub Actions and Terraform  
- Integrate **Monitoring and Alerts** (CloudWatch + SNS)  
- Use **Infrastructure as Code (IaC)** for full automation  

---

## 👤 Author
**Raemond*  
🌐 [GitHub Profile]([https://github.com/your-github-username](https://github.com/iam-arellano))
