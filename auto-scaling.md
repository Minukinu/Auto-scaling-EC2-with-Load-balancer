# AWS EC2 Auto Scaling with Load Balancer

## Project Overview

This project demonstrates how to implement EC2 Auto Scaling with Application Load Balancer on AWS.
The system automatically increases or decreases EC2 instances based on CPU utilization and distributes traffic using a Load Balancer.

This ensures:

* High availability
* Fault tolerance
* Scalability
* Load distribution
* Better performance
* 
## Technologies Used
* AWS EC2
* Auto Scaling Group
* Application Load Balancer
* Target Group
* Launch Template
* Amazon Linux 2023
* Apache Web Server
## Architecture


User
  |
Internet
  |
Application Load Balancer
  |
----------------------------
|            |             |
EC2         EC2          EC2
Instance    Instance     Instance
  |
Auto Scaling Group
  |
Launch Template
  |
AMI


---

## Project Steps

### Step 1: Launch EC2 Instance

* Create EC2 instance
* Install Apache
* Create web page
* Allow HTTP and SSH

Commands:

```
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

---

### Step 2: Create AMI

* Select EC2
* Actions
* Create Image
* Name: AutoScaling-AMI
### Step 3: Create Target Group

* Go to EC2
* Target Group
* Create Target Group
* HTTP Port 80

### Step 4: Create Load Balancer

* Application Load Balancer
* Internet Facing
* Port 80
* Attach Target Group

### Step 5: Create Launch Template

* Select AMI
* Select Security Group
* Select Instance Type
* Save Template
  
### Step 6: Create Auto Scaling Group

* Select Launch Template
* Select VPC
* Select Subnets
* Attach Load Balancer
* Set:

```
Minimum: 1
Desired: 2
Maximum: 3
```
### Step 7: Configure Scaling Policy

Metric:

```
CPU Utilization
```

Target:

```
50%
```
### Step 8: Test Auto Scaling

Install stress tool:

```
sudo yum install stress -y
stress --cpu 2 --timeout 300
```

New instance will launch automatically.

### Step 9: Test Load Balancer

Open Load Balancer DNS

```
http://load-balancer-dns
```

Refresh multiple times.

Traffic will go to different instances.
  
## Key Learnings

* How Load Balancer distributes traffic
* How Auto Scaling works
* How CPU-based scaling works
* How AMI is used in Launch Template
* High availability in AWS

## Author

Menika
AWS & PostgreSQL Learner
