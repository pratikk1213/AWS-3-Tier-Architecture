# 07 – Security Group Configuration

## Objective
Create a security group to control inbound and outbound traffic for the public web tier EC2 instance.

## Configuration Details

| Parameter | Configuration |
|---|---|
| Security Group Name | SG-Web-Tier |
| Description | Security group for public web tier EC2 instance |
| VPC | Project VPC |

## Inbound Rules

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

## Outbound Rules

Default outbound rule allowing all traffic to 0.0.0.0/0.

## Security Considerations

- SSH access is restricted to the administrator's public IP address.
- HTTP and HTTPS traffic is permitted for public web access.
- The security group follows a controlled inbound access approach.

## Verification

Verify the security group, associated VPC, inbound rules and outbound rules in the AWS EC2 console.

## 5. Screenshot Evidence

### 5.1 Security Group Overview

![Security Group Details](../Screenshots/06-Security-Groups/01-security-group-details.png)

### 5.2 Inbound Security Rules

![Inbound Rules Configuration](../Screenshots/06-Security-Groups/02-inbound-rules.png)

### 5.3 Outbound Security Rules

![Outbound Rules Configuration](../Screenshots/06-Security-Groups/03-outbound-rules.png)


## Status

Completed after successful creation and verification.
