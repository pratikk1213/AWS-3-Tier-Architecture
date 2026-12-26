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
The public subnet's route table requires a default route:

`0.0.0.0/0 → Internet Gateway`

### Security Groups
Security Groups act as virtual firewalls that control inbound and outbound traffic associated with EC2 instances.

## 6. Verification

The following configuration points should be verified:

- EC2 instance displays a Public IPv4 address.
- EC2 instance is associated with the intended VPC.
- Correct subnet association is maintained.
- Internet Gateway is attached to the VPC.
- Public subnet route table contains the appropriate internet route.
- Security Group permits only the required traffic.

## 7. Screenshots

Visual evidence is available in:

`05-Public-IP-Configuration/Screenshots/`

Screenshots include:
- Public IPv4 address details.
- EC2 networking configuration.
- VPC and subnet information.

## 8. Security Considerations

- Avoid exposing unnecessary ports to the internet.
- Restrict SSH access (port 22) to trusted IP addresses.
- Never expose sensitive services publicly without proper security controls.
- Follow the principle of least privilege.

## 9. Outcome

The Public IP configuration process was documented as part of the Project Sentinel networking infrastructure.

This stage establishes the public addressing component required for internet connectivity and prepares the infrastructure for subsequent deployment and testing.

## 10. Conclusion

Public IP addressing, combined with Internet Gateways, route tables and Security Groups, forms an important part of AWS public network connectivity.

Understanding these components helps build secure and reliable cloud infrastructure.
