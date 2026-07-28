# Simple CI/CD Pipeline without Docker (Nginx & GitHub Actions)

This project demonstrates a fully functional, lightweight **CI/CD pipeline** deployed on a local Ubuntu virtual machine using **VirtualBox**, **Nginx**, **GitHub Actions**, and a **Self-Hosted Runner**, without relying on Docker.

---

## 🚀 Architecture & Workflow

1. **Virtualization:** A local Ubuntu Server running on VirtualBox with a Bridged Network configuration for direct SSH access.
2. **Web Server:** Nginx configured to serve static HTML files directly from `/var/www/html/`.
3. **CI/CD Automation:** GitHub Actions configured with a Self-Hosted Runner listening for any push events to the `main` branch.
4. **Rollback Mechanism:** Tested branch merging and manual/automatic `git revert` strategies to instantly restore previous stable states when errors occur.

---

## 🛠️ Step-by-Step Implementation Guide

### 1. Setting up the Environment (VM & Nginx)
* Installed **Ubuntu Server** inside **VirtualBox**.
* Configured network adapter to **Bridged Adapter** to obtain a local IP address.
* Connected to the VM via **SSH** from the host machine:
  ```bash
  ssh username@your_vm_ip

  Installed and started Nginx:
  Bash

sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx

Verified accessibility by opening the VM's IP address in the Windows browser.

2. Configuring GitHub Actions Self-Hosted Runner

    Created a GitHub repository (my-second-pipeline).

    Navigated to Settings > Actions > Runners > New self-hosted runner and followed the installation commands on the Ubuntu VM to link it as an active listener.

3. Workflow Configuration (.github/workflows/deploy.yml)

The workflow automatically listens for pushes to the main branch and deploys the files:
name: Deploy Web Site to Local VM

on:
  push:
    branches: [ "main" ]

jobs:
  deploy:
    runs-on: self-hosted

    steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    - name: Deploy to Nginx
      run: |
        echo "🚀 Starting Deployment..."
        cp -r ./* /var/www/html/
        echo "✅ Deployment Finished Successfully!"


4. Testing & Rollback (Merge & Revert)

    Made adjustments to a test branch (modifying the index.html file) and merged it into main.

    Verified that the changes automatically reflected on the Nginx web server via the runner.

    Successfully tested a git revert on the main branch to roll back changes instantly to a stable version upon simulated developer errors.

---

قم بإنشاء ملف باسم `README.md` في جذع الريبو الخاص بك، وألصق هذا المحتوى فيه، ثم قم بعمل `commit` و `push`. 

عندما تكون جاهزاً لتجربة مشروع **Django** بدلاً من ملف الـ HTML البسيط وكيفية إعداده على نفس البيئة،
