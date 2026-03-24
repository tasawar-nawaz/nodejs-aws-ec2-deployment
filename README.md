# Node.js Application Deployment on AWS EC2

## Overview
This project demonstrates the deployment of a Node.js application on a cloud server using Amazon Web Services (AWS) EC2. It covers the complete workflow from local setup to remote server deployment using SSH.

---

## What I Did
- Deployed a Node.js application on an EC2 instance  
- Configured a Linux (Ubuntu) server environment  
- Managed environment variables using `.env`  
- Enabled external access via EC2 security groups  
- Connected to the server using SSH and deployed the app manually  

---

## Tech Stack
- Node.js  
- AWS EC2  
- Linux (Ubuntu)  
- Git & GitHub  

---

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/tasawar-nawaz/nodejs-aws-ec2-deployment.git
```

### 2. Create a `.env` file
```env
DOMAIN=""
PORT=3000
STATIC_DIR="./client"

PUBLISHABLE_KEY=""
SECRET_KEY=""
```

### 3. Install dependencies and run
```bash
npm install
npm run start
```

---

## AWS EC2 Setup

1. Created an EC2 instance (Ubuntu)  
2. Generated and used `.pem` key for SSH access  

### Connect to instance
```bash
ssh -i instance.pem ubuntu@<YOUR_EC2_PUBLIC_IP>
```

---

## Server Configuration

```bash
sudo apt update
sudo apt install git nodejs npm -y
```

---

## Deployment Steps

### 1. Clone project on EC2
```bash
git clone https://github.com/tasawar-nawaz/nodejs-aws-ec2-deployment.git
cd nodejs-aws-ec2-deployment
```

### 2. Setup environment variables
```bash
nano .env
```

### 3. Run application
```bash
npm install
npm run start
```

---

## Access Application

```
http://<YOUR_EC2_PUBLIC_IP>:3000
```

---

## Important Notes
- Configured EC2 Security Group to allow inbound traffic on port 3000  
- Used environment variables instead of hardcoding sensitive data  
- Application runs on a remote Linux server  

---

## Future Improvements
- Add CI/CD pipeline using GitHub Actions  
- Use PM2 for process management  
- Configure Nginx as reverse proxy  
- Add HTTPS using a domain  

---

## Status
Project successfully deployed and accessible via public IP.
