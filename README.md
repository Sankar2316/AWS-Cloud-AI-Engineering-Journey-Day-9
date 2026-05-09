# 🚀 Day 09 – Amazon EC2 Hands-On Practice

---

## 📌 Overview

On Day 09, I performed a hands-on practice using **Amazon EC2**, where I launched and configured a virtual server in AWS Cloud.

This session helped me understand the real workflow of deploying cloud-based applications.

---

# ☁️ What is Amazon EC2?

Amazon EC2 (Elastic Compute Cloud) is a service that provides scalable virtual servers in the cloud.

It allows users to:

* Launch virtual machines
* Host applications
* Scale resources
* Manage cloud workloads

---

# 🔑 Key Features of EC2

* Scalable virtual servers
* Multiple operating systems
* Pay-as-you-go pricing
* Secure access using key pairs
* Integration with AWS services

---

# 🧱 Steps Performed in Hands-On

## 1. Open AWS Console

Logged into AWS Management Console.

---

## 2. Launch EC2 Instance

Created a new EC2 virtual machine.

### Selected:

* Ubuntu Linux AMI
* t2.micro instance type

---

## 3. Configure Security Group

Allowed:

* SSH (Port 22)
* HTTP (Port 80)

---

## 4. Create Key Pair

Generated `.pem` key pair for secure SSH access.

---

## 5. Connect to EC2

Connected using SSH command:

```bash id="pw9kqc"
ssh -i mykey.pem ubuntu@public-ip
```

---

## 6. Install Web Server

Installed Apache web server:

```bash id="vzsm9j"
sudo apt update
sudo apt install apache2 -y
```

---

## 7. Access Web Application

Opened EC2 public IP in browser and verified web server deployment.

---

# ⚙️ EC2 Workflow Diagram

![EC2 Workflow](diagram.png)

### (Text Version)

```plaintext id="ecj13x"
User
   ↓
AWS Console
   ↓
Launch EC2
   ↓
Configure Security
   ↓
Connect using SSH
   ↓
Deploy Application
```

---

# 🔐 Security Best Practices

* Never expose private key
* Restrict security group access
* Use IAM roles
* Keep instances updated

---

# 🌍 Real-World Use Cases

1. Website hosting
2. Backend servers
3. Dev/Test environments
4. Machine learning workloads
5. API hosting
6. Remote development server
7. Docker container hosting
8. CI/CD pipelines
9. Batch processing
10. Cloud-based applications

---

# 🧠 What I Learned

* Launching EC2 instances
* Configuring security groups
* SSH connectivity
* Deploying applications on cloud servers

---

# 🚀 Next Step (Day 10)

* Advanced IAM & Security Concepts

---

# 📌 Author

**Sankar S**
Cloud & AI Learning Journey 🚀
