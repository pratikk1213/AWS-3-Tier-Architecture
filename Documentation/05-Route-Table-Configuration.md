# AWS Route Table Configuration

## 1. Overview

Configured public and private route tables inside Sentinel-VPC to control network traffic between subnets and external networks.

## 2. Public Route Table

**Name:** Sentinel-Public-RT

Associated subnets:
- Public-Web-AZ1
- Public-Web-AZ2

Routes:

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Internal VPC communication |
| 0.0.0.0/0 | Sentinel-IGW | Internet-bound IPv4 traffic |

## 3. Private Route Table

**Name:** Sentinel-Private-RT

Associated subnets:
- Private-App-AZ1
- Private-App-AZ2
- Private-DB-AZ1
- Private-DB-AZ2

Routes:

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Internal VPC communication |

No Internet Gateway or NAT Gateway route has been configured in this initial cost-conscious lab setup.

## 4. Implementation Steps

1. Created Sentinel-Public-RT.
2. Added the default IPv4 route through Sentinel-IGW.
3. Associated both public Web subnets.
4. Created Sentinel-Private-RT.
5. Associated all four private Application and Database subnets.
6. Verified route entries and subnet associations.

## 5. Screenshot Evidence

### 5.1 Route Tables Overview

![Route Tables Overview](../Screenshots/04-Route-Tables/01-route-tables-overview.png)

### 5.2 Public Route Configuration

![Public Route Details](../Screenshots/04-Route-Tables/02-public-route-details.png)

### 5.3 Public Subnet Associations

![Public Subnet Associations](../Screenshots/04-Route-Tables/03-public-subnet-associations.png)

### 5.4 Private Route Configuration

![Private Route Details](../Screenshots/04-Route-Tables/04-private-route-details.png)

### 5.5 Private Subnet Associations

![Private Subnet Associations](../Screenshots/04-Route-Tables/05-private-subnet-associations.png)

## 6. Key Learnings

- AWS route table configuration.
- Default route configuration.
- Internet Gateway routing.
- Public and private subnet associations.
- Network traffic management.

## 7. Implementation Status

Completed: Public and private route table creation, routing configuration, and subnet associations.

Pending: Public IP configuration, security groups, and connectivity testing.
