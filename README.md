# AWS Task 2 – VPC Networking and Linux EC2 Deployment

## Project Overview

This project demonstrates the creation of a custom AWS Virtual Private Cloud (VPC), configuration of public and private subnets, Internet Gateway, route tables, and deployment of an Ubuntu Linux EC2 instance in the public subnet.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Ubuntu Server 24.04 LTS
- Internet Gateway
- Route Tables
- Security Groups
- SSH

## AWS Network Architecture

| Resource | Name | CIDR |
|---|---|---|
| VPC | AWS-Task-2-VPC | 10.0.0.0/16 |
| Public Subnet | AWS-Task-2-Public-Subnet | 10.0.1.0/24 |
| Private Subnet | AWS-Task-2-Private-Subnet | 10.0.2.0/24 |
| Internet Gateway | AWS-Task-2-IGW | Attached to VPC |
| Public Route Table | AWS-Task-2-Public-RT | 0.0.0.0/0 → Internet Gateway |
| Private Route Table | AWS-Task-2-Private-RT | Local route only |

## EC2 Instance Configuration

| Configuration | Details |
|---|---|
| Instance Name | AWS-Task-2-Linux-EC2 |
| Operating System | Ubuntu 24.04.5 LTS |
| Instance Type | t3.micro |
| Architecture | 64-bit |
| VPC | AWS-Task-2-VPC |
| Subnet | AWS-Task-2-Public-Subnet |
| Security Group | AWS-Task-2-Linux-SG |
| Connection | SSH |
| SSH Port | 22 |

## Implementation Steps

1. Created a custom VPC with CIDR 10.0.0.0/16.
2. Created public and private subnets with /24 CIDR blocks.
3. Created and attached an Internet Gateway.
4. Created a public route table and configured Internet Gateway routing.
5. Associated the public subnet with the public route table.
6. Created a private route table and associated the private subnet.
7. Enabled automatic public IPv4 assignment for the public subnet.
8. Launched an Ubuntu 24.04.5 LTS EC2 instance in the public subnet.
9. Configured SSH access through a security group.
10. Connected to the Linux EC2 instance using SSH from WSL Ubuntu.
11. Verified the operating system, hostname, private IP and memory.

## Linux System Verification

| Component | Result |
|---|---|
| Hostname | ip-10-0-1-96 |
| Operating System | Ubuntu 24.04.5 LTS |
| Version | 24.04 |
| Private IP | 10.0.1.96 |
| Total Memory | 909 MiB |
| Available Memory | 594 MiB |

## Project Screenshots

The screenshots directory contains evidence of:

- VPC creation
- Public and private subnet creation
- Internet Gateway attachment
- Public and private route table configuration
- Subnet associations
- Public IPv4 auto-assignment
- EC2 launch configuration and running status
- Successful SSH connection
- Linux system information

## Result

Successfully created an AWS VPC with public and private subnets, configured Internet Gateway routing, and deployed and accessed an Ubuntu Linux EC2 instance through SSH.

