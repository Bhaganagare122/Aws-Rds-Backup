 # Step 1.1: Launch EC2 Instance

1.Go to EC2 → Launch instance

2.Name: Backup-EC2

3.AMI: Amazon Linux 

4.Instance type: t2.micro

5.Network settings:
(security group)

* Allow SSH (22)

* Allow HTTP (80)

* Launch instance

# Step 1.2: Connect to EC2
``` 
ssh -i key.pem ec2-user@<Public-IP>
```
# Step 1.3: Install Nginx Web Server
```
sudo yum update -y
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```
# Step 1.4: Create Test Data
```
cd /usr/share/nginx/html
vim backup.html
```
```
<h1>AWS Backup Project</h1>
<p>This EC2 instance contains test data for backup.</p>
```
# Verify in browser:
```
http://<EC2-Public-IP>
```
![alt text](<screenshots/Screenshot 2026-01-12 003324.png>)

# Step : Add Tag to EC2
backup = app-server

## PHASE 2: RDS DATABASE

 1.Go to RDS → Create database

 2.Choose:

 3.Standard create

 4.Engine: Mariadb

 5.Template: Free tier

 6.DB identifier: backup-rds-db

 7.Credentials:

 8.Username: admin
self managed .......autogenreted

 9.Password: password123

 10.Create database

 # Step : Add Tag to RDS
  bkp = yes
 

![alt text](<screenshots/Screenshot 2026-01-12 084800.png>)

 # Step 2.2: Insert Sample Data
 ```
 mysql -h <RDS-ENDPOINT> -u admin -p
```

```
CREATE DATABASE backup_test;
USE backup_test;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(50)
);

INSERT INTO users VALUES (1, 'Rushikesh', 'rushikesh@test.com');
```
    
# PHASE 3: AWS BACKUP SETUP
## Step 3.1: Create Backup Vault

 1.Go to AWS Backup → Backup vaults
![alt text](<screenshots/Screenshot 2026-01-12 203942.png>)

![alt text](<screenshots/Screenshot 2026-01-12 204601.png>)
 
 2.Click Create backup vault


 3.Name: Project-Backup-Vault

 4.Encryption: Default
 
 5.Create vault


# Step 3.2: Create Backup Plan

1.Go to AWS Backup → Backup plans

2.Click Create backup plan

3.Choose Build a new plan

4.Plan name: EC2-RDS-Backup-Plan
![alt text](<screenshots/Screenshot 2026-01-12 224302.png>)

# Step 3.3: Configure Backup Rule

1.Rule name: DailyBackupRule

2.Backup vault: Project-Backup-Vault

3.Backup frequency: Daily

4.Retention period: 7 days

# 5.Lifecycle: Optional (cold storage)

## Step 3.4: Assign Resources (IAM ROLE USED HERE)

1.Click Assign resources

2.Assignment name: EC2-RDS-Assignment

![alt text](<screenshots/Screenshot 2026-01-14 175930.png>)
  

3.IAM Role:

```
AWSBackupDefaultServiceRole
```
4.Resource type:

* EC2

* RDS

5.Select:

* EC2 instance tags:


* RDS database tag

6. Click Assign resources

# PHASE 4: VALIDATION & TESTING
## Step 4.1: Trigger On-Demand Backup

1.Go to AWS Backup → Protected resources

2.Select EC2 → Create on-demand backup


![alt text](<screenshots/Screenshot 2026-01-13 105549.png>)
3.Choose vault → Start backup

4.Repeat for RDS


# Step 4.2: Verify Backup Jobs

AWS Backup → Backup jobs

Confirm:

* EC2 backup → Completed

* RDS backup → Completed

![alt text](<screenshots/Screenshot 2026-01-14 190527.png>)

# Step 4.3: Verify Recovery Points

1.Go to Backup vault → Project-Backup-Vault

2.Confirm:

* EC2 recovery point

* RDS recovery point

![alt text](<screenshots/Screenshot 2026-01-13 112936.png>)

