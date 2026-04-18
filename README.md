# AWS EC2 & Docker Deployment: Apache Tomcat Lab

## 📌 Project Overview
This project demonstrates the deployment of a scalable **Apache Tomcat** application server using **Docker** on an **AWS EC2 (Amazon Linux 2023)** instance. The focus of this lab was to implement data persistence using **Docker Volumes** and secure remote management via **SSH**.

## 🚀 Technical Stack
* **Cloud Provider:** AWS (EC2)
* **OS:** Amazon Linux 2023
* **Containerization:** Docker
* **Web Server:** Apache Tomcat 8 (JRE8)
* **Security:** AWS Security Groups (Restricted SSH access to My IP)

## 🛠️ Infrastructure Implementation

### 1. Environment Setup
The EC2 instance was configured with a specific Security Group to allow traffic on:
* **Port 22 (SSH):** Restricted to my personal IP for secure administration.
* **Port 80 (HTTP):** Open to the internet to serve the web application.

### 2. Docker Architecture & Persistence
I implemented a **Docker Volume** to create a persistent bridge between the Host storage and the Container's deployment directory. This ensures that even if the container is deleted, the application data remains safe on the AWS host.

```bash
# Launching the container with Volume Mapping
docker run -d --name tomcat-production \
  -p 80:8080 \
  -v /opt/myapp:/usr/local/tomcat/webapps \
  tomcat:jre8
