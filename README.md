# AWS CloudWatch Monitoring and Alerting System

## Project Overview

This project demonstrates how to monitor an Amazon EC2 instance using AWS CloudWatch and automatically send email alerts when CPU utilization exceeds a defined threshold.

The monitoring system uses Amazon SNS to deliver notifications whenever the EC2 instance enters the ALARM state. CPU stress was generated on the instance to test the monitoring workflow.

---

## Architecture

EC2 Instance
      │
      ▼
CloudWatch Metrics
      │
      ▼
CloudWatch Alarm
      │
      ▼
SNS Topic
      │
      ▼
Email Notification

---

## AWS Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- IAM
- VPC
- Security Groups

---

## Features

- Real-time CPU monitoring
- CPU Utilization dashboard widget
- CloudWatch Alarm
- Email notifications through SNS
- Manual CPU stress testing
- Alarm returns to OK state automatically

---

## Project Workflow

1. Launch EC2 Instance
2. Configure Security Group
3. Connect using SSH
4. Create SNS Topic
5. Subscribe Email
6. Confirm Subscription
7. Create CloudWatch Alarm
8. Add CPU Dashboard Widget
9. Generate High CPU Load
10. Receive Email Alert
11. Stop CPU Stress
12. Alarm returns to OK

---

## Screenshots

All screenshots are available inside the **screenshots/** folder.

---

## Tools Used

- AWS Management Console
- Amazon Linux 2023
- Linux Commands
- SSH
- CloudWatch
- SNS

---

## Skills Demonstrated

- AWS Cloud
- Monitoring
- Alerting
- Linux
- Networking
- IAM
- EC2 Administration
- Troubleshooting

---

## Author

**SHAHA MOHAMMAD SIDDIK KAYYUM**

Cloud & DevOps Engineer (Learner)
