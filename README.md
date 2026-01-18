# EC2 Server Monitoring using CloudWatch

# Project Overview
This project demonstrates how to monitor an **EC2 instance** using **Amazon CloudWatch** and receive **email alerts** when CPU utilization crosses a defined threshold.  
It is a **hands-on AWS project** that helps understand server health monitoring, alarms, and notifications.
##  AWS Services Used
  **1. Amazon EC2** – Host the server to monitor  
  **2. Amazon CloudWatch** – Monitor metrics and create alarms  
  **3. Amazon SNS (Simple Notification Service)** – Send email alerts 

##  Project Concept
 The EC2 server is continuously monitored for **CPU usage**  
 When CPU utilization exceeds the set threshold (example: 70%), a **CloudWatch alarm triggers**  
 The alarm sends an **email notification** via SNS to the admin  

## Steps to Implement

### 1️⃣ Launch EC2 Instance
  Open AWS Console → EC2 → Launch Instance  
  Choose **Amazon Linux 2**  
  Instance type: **t2.micro**  
  Configure **security group**: allow **SSH (port 22)**  
  Launch and note **Public IP**

### 2️⃣ Monitor EC2 Using CloudWatch
   CloudWatch automatically tracks **CPU utilization**
   View **metrics** in CloudWatch dashboard  

### 3️⃣ Create SNS Topic (Alert System)
  Open **Amazon SNS → Topics → Create topic**  
  Add **email subscription**  
  Confirm subscription from your email  

### 4️⃣ Create CloudWatch Alarm
  Go to **CloudWatch → Alarms → Create Alarm**  
  Select **EC2 → CPUUtilization metric**  
  Set **threshold** (e.g., 70%)  
  Attach **SNS topic**  
  Alarm continuously monitors CPU usage  
