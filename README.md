# AWS VPC Traffic Flow and Security

## 📖 Overview

This project demonstrates the implementation of a secure and functional Amazon Virtual Private Cloud (VPC) environment on AWS. The objective was to understand how network traffic flows within a VPC and how AWS networking components work together to provide connectivity and security.

The project includes the creation and configuration of:

- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table
- Security Group
- Network ACL (NACL)

For branding purposes, all resources were named using the **Orange** naming convention.

---

## 🏗️ Architecture

```text
Internet
    │
    ▼
Orange Internet Gateway
    │
    ▼
Orange VPC (10.0.0.0/16)
    │
    ▼
Orange Route Table
    │
    ▼
Orange Public Subnet
    │
    ▼
Orange Security Group
    │
    ▼
EC2 Instance (Future Deployment)
```

---

## 🎯 Project Objectives

- Build a custom Amazon VPC.
- Create a public subnet.
- Enable internet connectivity through an Internet Gateway.
- Configure route tables for traffic routing.
- Implement Security Groups for instance-level security.
- Configure Network ACLs for subnet-level security.
- Understand how AWS networking components interact.

---

## 🛠️ Resources Created

| Resource | Name |
|-----------|--------|
| VPC | Orange VPC |
| Public Subnet | Orange Public Subnet |
| Internet Gateway | Orange IG |
| Route Table | Orange Route Table |
| Security Group | Orange Security Group |
| Network ACL | Orange Network ACL |

---

## 🚏 Route Table Configuration

The route table was configured to allow internet-bound traffic through the Internet Gateway.

| Destination | Target |
|------------|---------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Orange IG |

### Why?

The route:

```text
0.0.0.0/0 → Orange IG
```

ensures that all traffic destined outside the VPC is forwarded to the Internet Gateway, making the subnet a public subnet.

---

## 🔒 Security Group Configuration

### Inbound Rules

| Type | Protocol | Port | Source |
|--------|----------|------|--------|
| HTTP | TCP | 80 | 0.0.0.0/0 |

This rule allows users from anywhere on the internet to access web applications hosted within the VPC.

### Outbound Rules

| Type | Protocol | Port Range | Destination |
|--------|----------|------------|------------|
| All Traffic | All | All | 0.0.0.0/0 |

This allows resources to communicate with external services and the internet.

---

## 📋 Network ACL Configuration

### Inbound Rules

| Rule # | Type | Source | Action |
|---------|------|---------|--------|
| 100 | All Traffic | 0.0.0.0/0 | Allow |
| * | All Traffic | All | Deny |

### Outbound Rules

| Rule # | Type | Destination | Action |
|---------|------|------------|--------|
| 100 | All Traffic | 0.0.0.0/0 | Allow |
| * | All Traffic | All | Deny |

### Subnet Association

- Orange Public Subnet

---

## 🌐 Traffic Flow

When a user accesses a hosted application:

1. The request arrives from the Internet.
2. The Internet Gateway receives the request.
3. The Route Table directs the traffic into the VPC.
4. The Network ACL evaluates subnet-level rules.
5. The Security Group evaluates resource-level rules.
6. The request reaches the EC2 instance.
7. The response follows the reverse path back to the user.

---

## 🔑 Key Concepts Learned

### Amazon VPC

A logically isolated virtual network within AWS where resources can be launched securely.

### Route Tables

A collection of routing rules that determine where network traffic should be directed.

### Internet Gateway

A gateway that enables communication between resources in a VPC and the public internet.

### Security Groups

Stateful virtual firewalls attached to resources such as EC2 instances.

### Network ACLs

Stateless subnet-level firewalls that evaluate inbound and outbound traffic.

---

## 📚 Lessons Learned

- A subnet does not become public simply by attaching an Internet Gateway.
- A Route Table must include a route to the Internet Gateway.
- Security Groups operate at the resource level.
- Network ACLs operate at the subnet level.
- Security Groups are stateful while Network ACLs are stateless.
- AWS networking security is built using multiple layers of protection.

---

## 🚀 Skills Demonstrated

- Amazon VPC Configuration
- AWS Networking Fundamentals
- Route Table Management
- Internet Gateway Configuration
- Security Group Administration
- Network ACL Configuration
- Cloud Security Best Practices
- Network Traffic Flow Analysis

---

## 🧹 Cleanup

After completing the project, all AWS resources were deleted to avoid unnecessary charges:

- VPC
- Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Network ACLs

---

## 📌 Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Internet Gateway
- Route Tables
- Security Groups
- Network ACLs

---

### Author

**Khaled Ashraf**

Computer Science Graduate | Technical Support Engineer | Cloud & DevOps Enthusiast
