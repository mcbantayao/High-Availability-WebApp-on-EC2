# Highly Available Web Server Cluster (AWS)

## Architecture
- Application Load Balancer
- 2 EC2 Instances
- Auto Scaling Group
- Nginx Web Servers
- Multi-AZ Deployment

## Features
- Health checks
- Target Groups
- Security Groups (ALB-SG → WEB-SG)
- Public and Private Subnet Design

## Architecture Diagram
![Architecture](architecture/diagram.png)

## Setup Steps
1. Create VPC
2. Configure Subnets
3. Create Security Groups
4. Launch EC2
5. Configure Target Group
6. Create ALB# High-Availability-WebApp-on-EC2
