# AWS Subnet Configuration

## 1. Overview

Created six subnets inside the custom Amazon VPC named `Sentinel-VPC`.

The subnets divide the VPC network into smaller IP address ranges to organize the Web, Application, and Database tiers.

The subnets are distributed across two Availability Zones in the AWS Mumbai Region (`ap-south-1`).

## 2. VPC Details

| Parameter | Configuration |
|---|---|
| VPC Name | Sentinel-VPC |
| VPC CIDR | 10.0.0.0/16 |
| AWS Region | ap-south-1 |
| Total Subnets | 6 |
| Availability Zones | 2 |

## 3. Subnet Allocation

| Subnet Name | IPv4 CIDR | Network Tier |
|---|---|---|
| Public-Web-AZ1 | 10.0.1.0/24 | Web |
| Public-Web-AZ2 | 10.0.2.0/24 | Web |
| Private-App-AZ1 | 10.0.11.0/24 | Application |
| Private-App-AZ2 | 10.0.12.0/24 | Application |
| Private-DB-AZ1 | 10.0.21.0/24 | Database |
| Private-DB-AZ2 | 10.0.22.0/24 | Database |

**Note:** The subnet names represent their intended roles. Public and private routing will be configured separately using route tables and an Internet Gateway.

## 4. Why Multiple Subnets?

- Network segmentation: Separates different infrastructure layers.
- Security: Helps control communication between network tiers.
- Availability: Distributes resources across two Availability Zones.
- Network management: Makes IP address allocation and routing easier to manage.

## 5. Subnet Configuration Process

1. Opened Amazon VPC in the AWS Management Console.
2. Navigated to the Subnets section.
3. Selected the custom VPC `Sentinel-VPC`.
4. Configured six subnet CIDR blocks.
5. Distributed the subnets across two Availability Zones.
6. Created and verified all six subnets.

## 6. Verification

- All six subnets were created successfully.
- Each subnet belongs to Sentinel-VPC.
- Each subnet has a unique IPv4 CIDR block.
- Subnets are distributed across two Availability Zones.
- AWS subnet state shows Available.

## 7. Screenshot Evidence

### Subnet Overview

![Six Subnets Created](../Screenshots/02-Subnets/01-six-subnets-created.png)

### Individual Subnet Details

![Subnet Details](../Screenshots/02-Subnets/02-subnet-details.png)

## 8. Key Learnings

- Understanding AWS subnet architecture.
- IPv4 CIDR allocation and subnetting.
- Availability Zone distribution.
- Network segmentation.
- Difference between subnet creation and public/private routing.

## 9. Implementation Status

**Status:** Subnet Creation Completed

**Next Step:** Internet Gateway and Route Table Configuration.
