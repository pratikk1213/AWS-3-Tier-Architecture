# AWS 3-Tier Architecture – Infrastructure Plan

## 1. Network Design

- VPC CIDR: 10.0.0.0/16
- AWS Region: Asia Pacific (Mumbai) – ap-south-1
- Availability Zones: 2

## 2. Subnet Allocation

| Subnet | CIDR | Type |
|---|---|---|
| Public-Web-AZ1 | 10.0.1.0/24 | Public |
| Public-Web-AZ2 | 10.0.2.0/24 | Public |
| Private-App-AZ1 | 10.0.11.0/24 | Private |
| Private-App-AZ2 | 10.0.12.0/24 | Private |
| Private-DB-AZ1 | 10.0.21.0/24 | Private |
| Private-DB-AZ2 | 10.0.22.0/24 | Private |

## 3. Infrastructure Components

- Amazon VPC
- Internet Gateway
- Public and Private Subnets
- Route Tables
- Amazon EC2
- Amazon RDS
- Security Groups

## 4. Security Strategy

- Restrict SSH access to the administrator's IP.
- Allow application traffic only from the web tier.
- Restrict database access to the application tier.
- Disable public access to RDS.
- Apply least-privilege security rules.

## 5. Cost Optimization

- Avoid unnecessary NAT Gateway charges.
- Use small instance types where eligible.
- Use Single-AZ database deployment initially.
- Monitor AWS billing and credit usage.
- Delete resources when the project is not in use.

## 6. Project Goal

Build and test a secure three-tier AWS infrastructure while developing practical cloud networking, infrastructure deployment, and troubleshooting skills.
