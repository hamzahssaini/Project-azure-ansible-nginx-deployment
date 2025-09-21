# 🚀 Automated Nginx Deployment on Azure VM using Ansible

## 📌 Project Overview
This project demonstrates how to deploy a **Linux virtual machine on Microsoft Azure** and automate the installation and configuration of **Nginx** using **Ansible**.

**Tools & Technologies:**
- Microsoft Azure  
- Azure CLI  
- Ubuntu 22.04 LTS  
- Ansible  
- Nginx  

---

## 🏗️ Architecture
The deployment consists of the following components:

- **Azure Resource Group** → container for all resources  
- **Azure Virtual Machine (Ubuntu 22.04)** → hosting the Nginx web server  
- **Azure Networking** → NSG rules for SSH (22) and HTTP (80)  
- **Ansible (local execution)** → automates installation and configuration of Nginx  
- **Web Application** → custom HTML page deployed via Ansible  

### Diagram
![Project Architecture](images/architecture-diagram.png)

---

## ⚙️ Implementation Steps

The detailed implementation steps are documented in the full project report 👉 [Project_Report.pdf](Project_Report.pdf).

### 📷 Screenshots
![Azure CLI Resource Group](images/resource-group.png)  
![VM Creation](images/vm-creation.png)  
![Ansible Playbook Execution](images/ansible-run.png)  
![Final Webpage](images/final-webpage.png)  

---

## 👤 Author
**Hamza Hssaini**  
🔗 [LinkedIn](http://www.linkedin.com/in/hamza-hssaini)
