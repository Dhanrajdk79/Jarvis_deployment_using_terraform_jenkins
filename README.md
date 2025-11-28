### 🚀 Terraform + Jenkins – Automated Deployment for Voice Assistant
## 🤖 Project: J.A.R.V.I.S Deployment Pipeline

A fully automated setup for provisioning an EC2 instance, installing Jenkins, configuring CI/CD, and deploying your Voice Assistant application — all using Terraform and Jenkins.

## 📌 Overview

This repository brings together Terraform and Jenkins to build an end-to-end automated deployment pipeline.

## What this project does:

🌍 Creates AWS infrastructure using Terraform

🖥️ Launches an EC2 instance with required security groups

🔧 Automatically installs Jenkins on the EC2 VM

🔄 Sets up a complete CI/CD pipeline

🚀 Auto-deploys your Voice Assistant code on every push

🔑 Integrates GitHub Webhooks, SSH keys & Jenkins credentials

Whether you're automating a personal assistant app or building cloud infra skills, this project is a complete hands-on solution.

## 1️⃣ Terraform Setup
📁 Folder Structure
project-root/
│── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── user_data.sh
│── jenkins/
│   ├── Jenkinsfile
│── README.md

🧩 provider.tf
provider "aws" {
  region = var.aws_region
}

🛠 variables.tf
variable "aws_region" {
  default = "ap-south-1"
}

variable "instance_type" {
  default = "t2.micro"
}

variable "key_name" {
  default = "my-terraform-key"
}

🏗 main.tf
resource "aws_instance" "jenkins_server" {
  ami           = var.ami_id
  instance_type = var.instance_type
  key_name      = var.key_name

  user_data = file("user_data.sh")

  tags = {
    Name = "Jenkins-Automation-Server"
  }
}

output "public_ip" {
  value = aws_instance.jenkins_server.public_ip
}

## 🧨 user_data.sh
#!/bin/bash
apt update -y
apt install fontconfig openjdk-17-jre -y
wget -O /usr/share/keyrings/jenkins-key.gpg https://pkg.jenkins.io/debian/jenkins.io.key
echo deb [signed-by=/usr/share/keyrings/jenkins-key.gpg] \
  https://pkg.jenkins.io/debian binary/ | tee \
  /etc/apt/sources.list.d/jenkins.list

apt update -y
apt install jenkins -y
systemctl enable jenkins
systemctl start jenkins

## ▶️ Deploy Terraform
terraform init
terraform plan
terraform apply -auto-approve


After apply, note the Public IP — this is where your Jenkins server runs.

2️⃣ Jenkins Installation on EC2

Once Terraform deploys the server:

Visit: http://<public-ip>:8080

Unlock Jenkins using the admin key:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

![Jenkins](./Images/Jenkins.PNG)

Install default plugins

Create admin user → Dashboard ready!

3️⃣ Jenkinsfile (CI/CD Pipeline)
pipeline {
    agent any

    stages {

        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR-USERNAME/YOUR-REPO.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                pip install -r requirements.txt
                '''
            }
        }

        stage('Launch Voice Assistant') {
            steps {
                sh '''
                python3 main.py
                '''
            }
        }
    }
}

4️⃣ GitHub Webhook Setup
![Webhock](./Images/webhock.PNG)

Go to:
GitHub Repo → Settings → Webhooks → Add Webhook

URL: http://<your-public-ip>:8080/github-webhook/

Content type: application/json

Events: "Send me everything"

This makes Jenkins react automatically to every push.

5️⃣ Add SSH Credentials to Jenkins

Navigate to:
Jenkins → Manage Credentials → Global → Add Credentials

Kind: SSH Username with Private Key

Username: ubuntu

Private Key: paste your .pem key

ID: ec2-ssh

Jenkins can now access the EC2 machine securely.

6️⃣ Deployment Workflow
![EC2](./Images/EC2.PNG)

Every time you push new code:

GitHub triggers a webhook

Jenkins pulls the changes

Pipeline installs dependencies

Your Voice Assistant app gets deployed instantly

This keeps your application running with zero manual effort!

✅ Final Checklist

✔ Terraform files configured
✔ EC2 created with Jenkins pre-installed
✔ Jenkins pipeline set
✔ Webhook connected
✔ Automatic deployments working