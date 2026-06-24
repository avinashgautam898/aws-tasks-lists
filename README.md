# AWS Hands-On Practice ☁️

A collection of practical AWS implementation tasks completed while learning Cloud Computing and DevOps.

This repository contains real-world AWS labs, architecture diagrams, screenshots, implementation steps, and documentation covering IAM, EC2, S3, AMI, EBS, Snapshots, and AWS CLI operations.

---

## Skills Demonstrated

- AWS Identity and Access Management (IAM)
- AWS CLI
- Amazon EC2
- Amazon S3
- Amazon EBS
- EBS Snapshots
- Amazon Machine Images (AMI)
- Cross-Region Resource Migration
- Access Control & Security
- Static Website Hosting
- Linux Administration

---

## AWS Services Used

| Service | Usage |
|----------|--------|
| IAM | User, Group & Policy Management |
| S3 | Storage, Static Website Hosting, Presigned URLs |
| EC2 | Linux Server Deployment |
| EBS | Persistent Block Storage |
| AMI | Image Creation & Sharing |
| AWS CLI | Infrastructure Management |
| Snapshot | Backup & Recovery |

---

# Completed Tasks

## IAM & Security

### Task 01 – IAM User, Group & Custom S3 Policy
- Created IAM User (Ram)
- Created DevOps Group
- Added User to Group
- Created Custom S3 Read/List Policy
- Attached Policy to Group

### Task 02 – Region Specific IAM Policy
- Created IAM User (Sita)
- Configured RDS Read/List Access
- Restricted Access to Mumbai Region (ap-south-1)

### Task 03 – Time-Based EC2 Access
- Created IAM User (Virat)
- Granted EC2 Full Access
- Implemented Time-Restricted Policy

### Task 04 – AWS CLI Administration
- Configured AWS CLI
- Created Users and Groups via CLI
- Created Custom IAM Policies
- Attached Policies using CLI
- Performed S3 Operations

---

## Amazon S3

### Task 05 – Static Website Hosting
- Hosted Static Website on S3
- Configured Public Access
- Enabled Static Website Hosting

### Task 06 – S3 Bucket Operations via CLI
- Created Bucket using CLI
- Deleted Bucket using CLI
- Applied Custom Bucket Permissions

### Task 09 – Presigned URL
- Uploaded Resume to S3
- Generated Presigned URL
- Configured Expiration Time

---

## Amazon EC2

### Task 07 – EC2 Web Hosting
- Launched Ubuntu EC2 Instance
- Installed Apache2
- Hosted Website
- Configured Security Groups

---

## Amazon Machine Images (AMI)

### Task 10 – AMI Visibility Management
- Created AMI
- Modified AMI Visibility
- Configured Public Access Controls

### Task 11 – Cross-Region AMI Copy
- Hosted Website on EC2
- Created Custom AMI
- Copied AMI from Mumbai to North Virginia
- Launched New Instance from Copied AMI

### Task 12 – Cross-Account AMI Sharing
- Created AMI
- Shared AMI Between AWS Accounts

---

## Amazon EBS & Snapshots

### Task 13 – Persistent EBS Volume
- Configured Volume Persistence
- Prevented Volume Deletion on Instance Termination

### Task 14 – Snapshot Backup & Cross-Region Restore
- Created EBS Volume
- Created Snapshot
- Copied Snapshot to Another Region
- Restored Volume from Snapshot
- Attached Volume to EC2 Instance


## Repository Structure

```text
aws-hands-on-practice/

├── IAM/
│   ├── Task-01-IAM-User-Group-Policy
│   ├── Task-02-Region-Specific-Policy
│   ├── Task-03-Time-Based-Access
│   └── Task-04-AWS-CLI-Administration
│
├── S3/
│   ├── Task-05-Static-Website-Hosting
│   ├── Task-06-Bucket-Operations-CLI
│   └── Task-09-Presigned-URL
│
├── EC2/
│   └── Task-07-EC2-Web-Hosting
│
├── AMI/
│   ├── Task-10-AMI-Visibility
│   ├── Task-11-Cross-Region-AMI
│   └── Task-12-Cross-Account-AMI
│
├── EBS/
│   ├── Task-13-Persistent-Volume
│   └── Task-14-Snapshot-Cross-Region
│
└── README.md
```

---

## Author

**Avinash Gautam**

Cloud & DevOps Enthusiast

**Skills:** AWS • Linux • Docker • Kubernetes • Git • GitHub • CI/CD
