# Internet Gateway Configuration

## 1. Overview

Created an Internet Gateway for Sentinel-VPC to enable internet connectivity for resources in the public subnets.

## 2. Configuration

| Parameter | Value |
|---|---|
| Internet Gateway Name | Sentinel-IGW |
| VPC Name | Sentinel-VPC |
| AWS Region | ap-south-1 |
| Status | Attached |

## 3. Implementation Steps

1. Opened Amazon VPC in AWS Console.
2. Created an Internet Gateway named Sentinel-IGW.
3. Selected the newly created Internet Gateway.
4. Attached it to Sentinel-VPC.
5. Verified the attachment status.

## 4. Screenshot Evidence

### Internet Gateway Attachment

![Internet Gateway Attached](../Screenshots/03-Internet-Gateway/01-internet-gateway-attached.png)

## 5. Key Learnings

- Understanding AWS Internet Gateway.
- Connecting an Internet Gateway to a VPC.
- Understanding internet connectivity in AWS networking.

## 6. Implementation Status

Completed: Internet Gateway creation and VPC attachment.

Next: Public and Private Route Table Configuration.
