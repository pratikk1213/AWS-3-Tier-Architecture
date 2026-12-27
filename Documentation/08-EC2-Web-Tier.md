# 08 – EC2 Web Tier Configuration

## 1. Objective

Deploy an Amazon EC2 instance in the public subnet of the AWS VPC to serve as the Web Tier in the three-tier architecture.

The instance will provide the foundation for hosting a web server and handling incoming HTTP/HTTPS traffic.

## 2. EC2 Instance Details

| Parameter | Configuration |
|---|---|
| Instance Name | EC2-Web-Server |
| Operating System | Amazon Linux 2023 |
| Architecture | 64-bit (x86) |
| Instance Type | t3.micro |
| Storage | 8 GiB gp3 |
| Region | Asia Pacific (Mumbai) |
| Instance State | Running |

## 3. Network Configuration

| Parameter | Configuration |
|---|---|
| VPC | Sentinel-VPC |
| Subnet | Public-Web-AZ1 |
| Auto-Assign Public IP | Enabled |
| Security Group | SG-Web-Tier |
| Internet Connectivity | Through Internet Gateway |

## 4. Security Configuration

The EC2 instance is associated with the previously created security group `SG-Web-Tier`.

Configured inbound access:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Administrator's IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

Outbound traffic follows the configured default security group rule.

## 5. Key Pair Configuration

| Parameter | Configuration |
|---|---|
| Key Pair Name | AWS-3Tier-Web-Key |
| Key Pair Type | RSA |
| Private Key Format | PEM |

The private key is stored securely and is not included in the GitHub repository.

## 6. Screenshot Evidence

### 6.1 EC2 Instance Overview

![EC2 Instance Overview](../Screenshots/07-EC2-Web-Tier/01-EC2-Instance-Overview.png)

### 6.2 EC2 Network Configuration

![EC2 Network Configuration](../Screenshots/07-EC2-Web-Tier/02-EC2-Network-Configuration.png)

### 6.3 EC2 Public IP Configuration

![EC2 Public IP](../Screenshots/07-EC2-Web-Tier/03-EC2-Public-IP.png)

### 6.4 EC2 Instance Status Checks

![EC2 Status Checks](../Screenshots/07-EC2-Web-Tier/04-EC2-Status-Checks.png)

## 7. Verification

The following configurations are verified through the AWS EC2 console:

- EC2 instance successfully launched.
- Instance state is Running.
- Instance is deployed in the intended public subnet.
- Public IPv4 address is assigned.
- Correct security group is associated.
- Instance status checks have passed.

## 8. Key Learnings

- Understanding EC2 instance deployment.
- Selecting appropriate Amazon Machine Images (AMI).
- Configuring instance types and storage.
- Deploying EC2 instances inside a custom VPC.
- Associating public subnets and security groups.
- Understanding public IPv4 address assignment.
- Managing EC2 key pairs securely.

## 9. Current Status

EC2 Web Tier instance creation and initial configuration completed.

**Next Step:** Establish SSH connectivity, configure the web server and deploy a test webpage.
