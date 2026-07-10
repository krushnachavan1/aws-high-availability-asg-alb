# AWS High Availability Infrastructure using Application Load Balancer & Auto Scaling Group

## Project Overview

This project demonstrates the deployment of a highly available web application infrastructure on AWS using an **Application Load Balancer (ALB)**, **Launch Template**, **Target Group**, **Auto Scaling Group (ASG)**, and **CloudWatch Target Tracking Scaling Policy**.

The infrastructure distributes incoming traffic across multiple EC2 instances while maintaining high availability.

---

## Architecture


```text
                         Internet
                             │
                             ▼
              ┌──────────────────────────┐
              │ Application Load Balancer│
              └─────────────┬────────────┘
                            │
                            ▼
                    ┌────────────────┐
                    │  Target Group  │
                    └───────┬────────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
      EC2 Instance 1                 EC2 Instance 2
            ▲                               ▲
            └───────────────┬───────────────┘
                            │
                 Auto Scaling Group (ASG)
                            │
                    Launch Template
                            │
                  Amazon Linux 2023
                            │
       CloudWatch Target Tracking Policy
```

---

## AWS Services Used

- Amazon EC2
- Launch Template
- Application Load Balancer (ALB)
- Target Group
- Auto Scaling Group (ASG)
- Amazon CloudWatch
- Security Groups

---

## Project Workflow

### 1. Create Launch Template

Created a Launch Template using **Amazon Linux 2023**.

![Launch Template](./Image/01-launch-template-created.png)

---

### 2. Create Target Group

Created a Target Group to register EC2 instances behind the load balancer.

![Target Group](./Image/02-target-group-created.png)

---

### 3. Create Application Load Balancer

Configured an Internet-facing Application Load Balancer and attached the Target Group.

![Application Load Balancer](./Image/03-application-load-balancer-created.png)

---

### 4. Create Auto Scaling Group

Created an Auto Scaling Group using the Launch Template.

![Auto Scaling Group](./Image/04-auto-scaling-group-created.png)

---

### 5. Verify Target Group Health

Verified that the EC2 instances were registered and healthy.

![Target Group Health](./Image/05-target-group-healthy.png)

---

### 6. Verify Application via ALB

Verified the application using the Application Load Balancer DNS.

![Application Running](./Image/06-application-running-via-alb.png)

---

### 7. Verify EC2 Instances

Verified that the Auto Scaling Group launched and maintained healthy EC2 instances.

![EC2 Instances](./Image/07-ec2-instances-running.png)

---

### 8. Configure CloudWatch Target Tracking

Configured a Target Tracking Scaling Policy using CloudWatch.

![CloudWatch Alarms](./Image/08-cloudwatch-alarms-created.png)

---

## Project Highlights

- Built a highly available infrastructure on AWS.
- Configured an Application Load Balancer for traffic distribution.
- Automated EC2 deployment using Launch Templates.
- Maintained application availability using Auto Scaling Groups.
- Configured CloudWatch Target Tracking Scaling Policy.
- Verified Target Group health and application accessibility.

---

## Skills Demonstrated

- Amazon EC2
- Launch Templates
- Application Load Balancer (ALB)
- Target Groups
- Auto Scaling Groups (ASG)
- Amazon CloudWatch
- High Availability
- Load Balancing

---

## Author

**Krushna Chavan**

Aspiring Cloud & DevOps Engineer
