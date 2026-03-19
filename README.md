
# ☁️ Cloud-Sync: Automated Linux-to-AWS Backup System

![Bash](https://img.shields.io/badge/Language-Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS%20S3-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production--Ready-success?style=for-the-badge)
 
## 📖 Project Overview
Data loss can be a nightmare for any developer or business. **Cloud-Sync** is a lightweight yet robust automation tool designed to bridge the gap between local Linux environments and the AWS Cloud. 

This project automates the compression, timestamping, and secure transmission of critical data to **Amazon S3**, ensuring a reliable Disaster Recovery (DR) strategy with zero manual intervention.
 
---

## 🛠️ Why This Project? 
As a **Computer Science Graduate**, I designed this system to follow industry-standard DevOps practices:
* **Security:** Implements AWS IAM programmatic access (Secret/Access Keys) rather than risky root access.
* **Storage Optimization:** Includes a **7-Day Retention Policy** that automatically purges old backups to save on cloud costs.
* **Linux Standards:** Adheres to the **Filesystem Hierarchy Standard (FHS)** by utilizing `/usr/local/bin` and `/var/log`.
* **Error Handling:** Features integrated logging to track successes and failures for audit trails.

---

## 🚀 How It Works (Step-by-Step)
1.  **Validation:** The script verifies the existence of the source directory.
2.  **Archiving:** Uses `tar` with Gzip compression to reduce bandwidth and storage usage.
3.  **Timestamping:** Appends a `YYYY-MM-DD` stamp to every file for easy version tracking.
4.  **Cloud Migration:** Uses the AWS CLI to sync the local archive to a specific S3 bucket.
5.  **Housekeeping:** Deletes the local temporary archive and cleans up cloud files older than 7 days.

---

## 💻 Example Usage (Real-World Scenario)

### **Scenario: Backing up a Web Server Configuration**
Imagine you are managing a WordPress site. You need to back up the `/var/www/html` folder every night.

### **1. Manual Run (for Testing):**
```bash
# Execute the script manually to ensure everything is configured
sudo /usr/local/bin/backup.sh
```
---

## 💻 Installation & Deployment

### 1. Prerequisites
* A Linux environment (Ubuntu, Debian, or WSL).
* An AWS Account with an S3 Bucket created.
* AWS CLI installed: `sudo apt install awscli -y`

### 2. AWS Configuration
Run the following command to link your local machine to your AWS account:
```bash
aws configure
# Enter your AWS Access Key, Secret Key, and Region.
```
---

## 3. Deployment Commands
```
# Move the script to the global binary folder
sudo mv backup.sh /usr/local/bin/backup.sh
sudo chmod +x /usr/local/bin/backup.sh

# Initialize the log file
sudo touch /var/log/backup.log
sudo chmod 666 /var/log/backup.log
```
---

## ⏰ Automation (The "Set-and-Forget" Part)
To run this backup every night at 00:00 (Midnight), add this line to your Crontab (`crontab -e`):

```
0 0 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```
---

## 📈 System Logs (Expected Output)
Check your logs at `/var/log/backup.log` to see the system in action:

```
[2026-03-18] INFO: Starting Cloud-Sync lifecycle...
[2026-03-18] SUCCESS: Compression complete (backup_2026-03-18.tar.gz).
[2026-03-18] UPLOAD: File successfully migrated to s3://my-backup-bucket/.
[2026-03-18] CLEANUP: Temporary files removed. System Healthy.
```
---

## ✍️ Author
Prabhakar Rayal B.Tech CSE | Graphic Era Hill University 📍 Rishikesh, Uttarakhand, India

[GitHub Profile](https://github.com/Prabhakarrayal), 

[LinkedIn Profile](https://in.linkedin.com/in/prabhakar-rayal-6639682), 

[Naukari Profile](https://www.naukri.com/mnjuser/profile?id=&altresid)

---

## ⭐ Support
If this project helped you understand cloud automation or Bash scripting, please Star ⭐ this repository! It helps me know the project is useful to the community.
