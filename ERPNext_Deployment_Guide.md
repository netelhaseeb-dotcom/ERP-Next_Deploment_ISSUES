# ERPNext Deployment Guide (Self-Hosted on Ubuntu 22.04)

## 📌 Overview
ERPNext is an open-source, full-stack ERP system built on the Frappe Framework. It integrates accounting, inventory, sales, manufacturing, HR, and more into a single platform.

This guide covers **how to deploy ERPNext** step-by-step and **common hurdles** faced during deployment — with fixes.

---

## 🚀 System Requirements

| Resource  | Minimum         | Recommended (Production) |
|-----------|-----------------|--------------------------|
| CPU       | 2 cores         | 4+ cores                 |
| RAM       | 4 GB            | 8 GB                     |
| Storage   | 40 GB SSD       | 80+ GB SSD               |
| OS        | Ubuntu 22.04 LTS| Ubuntu 22.04 LTS         |

---

## 🛠 Step-by-Step Installation

### **1. Update Server & Install Dependencies**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git python3-dev python3.10-venv python3-pip mariadb-server mariadb-client redis-server curl libmysqlclient-dev xvfb libfontconfig wkhtmltopdf -y
```

---

### **2. Configure MariaDB**
```bash
sudo mysql_secure_installation
sudo mysql -u root -p
```
Inside MariaDB:
```sql
SET GLOBAL innodb_file_format=Barracuda;
SET GLOBAL innodb_file_per_table=1;
SET GLOBAL innodb_large_prefix=1;
exit;
```

---

### **3. Install Node.js, Yarn, and Bench CLI**
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g yarn
sudo pip3 install frappe-bench
```

---

### **4. Create a New Bench Instance**
```bash
bench init my-bench --frappe-branch version-15
cd my-bench
```

---

### **5. Create a New Site**
```bash
bench new-site mysite.local
```
- Enter MySQL root password  
- Set ERPNext admin password  

---

### **6. Get and Install ERPNext**
```bash
bench get-app erpnext --branch version-15
bench --site mysite.local install-app erpnext
```

---

### **7. Start Development Server**
```bash
bench start
```
Access in browser:  
```
http://localhost:8000
```

---

### **8. Setup for Production**
```bash
sudo bench setup production $USER
```
- Configures NGINX, Supervisor, and background workers.

---

## ⚠ Common Hurdles & Fixes

| Hurdle                | Cause                                             | Fix |
|-----------------------|---------------------------------------------------|-----|
| **Version mismatches**| Wrong Python, MariaDB, Node.js versions           | Check ERPNext docs for version compatibility |
| **wkhtmltopdf errors**| Wrong PDF generator version                        | Install ERPNext-recommended wkhtmltopdf build |
| **MariaDB performance**| Default config is not optimized                  | Apply recommended `my.cnf` from ERPNext docs |
| **Redis not running** | Background jobs fail                              | `sudo systemctl restart redis-server` |
| **SMTP errors**       | Email misconfiguration                            | Test credentials in ERPNext email setup |
| **SSL issues**        | Domain/DNS not set up correctly                   | Ensure DNS points to server before SSL install |
| **Over-customization**| Upgrade problems                                  | Keep custom apps separate from core |
| **Data migration**    | Incompatible data formats                         | Clean & test data before import |

---

## ✅ Tips for a Smooth Deployment
- Use a **fresh Ubuntu server** to avoid conflicts.  
- Always test in **development mode** before going live.  
- Set up **automated backups** for database and files.  
- Keep a **staging site** for testing updates and new features.  
- Document all customizations.  

---

## 📖 Resources
- [ERPNext Official Docs](https://docs.erpnext.com)
- [Frappe Framework Docs](https://frappeframework.com/docs)
- [ERPNext GitHub Repository](https://github.com/frappe/erpnext)

---
