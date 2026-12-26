# 06 – Public IP Configuration

## 1. Overview
This document covers the configuration and verification of a Public IPv4 address for the AWS Project Sentinel infrastructure.

A Public IP address enables an EC2 instance to communicate with external networks over the internet when the required networking components and security configurations are in place.

## 2. Objectives
- Understand Public IPv4 addressing in AWS.
- Configure public connectivity for an EC2 instance.
- Understand the role of Internet Gateways.
- Verify the association between EC2, VPC and Subnet.
- Understand AWS network security requirements.

## 3. AWS Services Used
- Amazon EC2
- Amazon VPC
- Internet Gateway
- Route Tables
- Security Groups

## 4. Configuration Details

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Service | Amazon EC2 |
| Address Type | Public IPv4 |
| Network | Project Sentinel VPC |
| Connectivity | Internet Gateway |
| Traffic Control | Security Groups |

## 5. Technical Explanation

### Public IPv4 Address
A Public IPv4 address allows an EC2 instance to communicate with the internet.

### Internet Gateway
An Internet Gateway provides a connection between the VPC and the public internet.

### Route Table
The public subnet's route table requires a default route
