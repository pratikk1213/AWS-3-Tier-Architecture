# AWS Subnet Configuration

## 1. Overview

Created six subnets inside the custom AWS Virtual Private Cloud (VPC) named Sentinel-VPC.

The subnets divide the VPC network into smaller IP address ranges to organize the Web, Application, and Database tiers.

The subnets are distributed across two Availability Zones in the AWS Mumbai Region (ap-south-1).

## 2. VPC Details

| Parameter | Configuration |
|---|---|
| VPC Name | Sentinel-VPC |
| VPC CIDR | 10.0.0.0/16 |
| AWS Region | ap-south-1 |
| Total Subnets | 6 |
| Availability Zones | 2 |

## 3. Subnet Allocation

| Subnet Name | IPv4 CIDR | Intended Tier |
|---|---|---|
| Public-Web-AZ1 | 10.0.1.0/24 | Web |
| Public-Web-AZ2 | 10.0.2.0/24 | Web |
| Private-App-AZ1 | 10.0.11.0/24 | Application |
| Private-App-AZ2 | 10.0.12.0/24 | Application |
| Private-DB-AZ1 | 10.0.21.0/24 | Database |
| Private-DB-AZ2 | 10.0.22.0/24 | Database |

**Note:** Public and private are intended subnet roles at this stage. Actual public or private routing will be configured using route tables and an Internet Gateway.

## 4. Why Subnet Segmentation?

- Separates Web, Application, and Database resources.
- Organizes IP address allocation.
- Helps implement network security.
- Supports availability across multiple Availability Zones.
- Makes network management easier.

## 5. Implementation Steps

1. Opened Amazon VPC in AWS Management Console.
2. Navigated to the Subnets section.
3. Selected the custom VPC Sentinel-VPC.
4. Configured six IPv4 CIDR blocks.
5. Distributed the subnets across two Availability Zones.
6. Created and verified all six subnets.

## 6. Verification

- Six subnets created successfully.
- All subnets associated with Sentinel-VPC.
- Unique IPv4 CIDR blocks assigned.
- Two Availability Zones selected.
- All subnet states verified as Available.

## 7. Screenshot Evidence

### 7.1 Complete Subnet Overview

![Six Subnets Overview](../Screenshots/02-Subnets/01-six-subnets-overview.png)

### 7.2 Public Web Subnets

**Public-Web-AZ1**

![Public Web AZ1](../Screenshots/02-Subnets/02-public-web-az1.png)

**Public-Web-AZ2**

![Public Web AZ2](../Screenshots/02-Subnets/03-public-web-az2.png)

### 7.3 Private Application Subnets

**Private-App-AZ1**

![Private App AZ1](../Screenshots/02-Subnets/04-private-app-az1.png)

**Private-App-AZ2**

![Private App AZ2](../Screenshots/02-Subnets/05-private-app-az2.png)

### 7.4 Private Database Subnets

**Private-DB-AZ1**

![Private DB AZ1](../Screenshots/02-Subnets/06-private-db-az1.png)

**Private-DB-AZ2**

![Private DB AZ2](../Screenshots/02-Subnets/07-private-db-az2.png)



## 8. Key Learnings

- AWS subnet creation and configuration.
- IPv4 CIDR allocation.
- Subnet segmentation.
- Availability Zone distribution.
- Difference between subnet creation and public/private routing.

## 9. Implementation Status

**Completed:** VPC subnet creation and verification.

**Pending:** Internet Gateway, route tables, and public/private routing configuration.
