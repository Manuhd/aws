# Hosting a Website on AWS EC2 using Apache and MobaXterm

### 🧩 Prerequisites

- AWS Account

- Created VPC, Public Subnet, Internet Gateway (IGW), and Route Table with route 0.0.0.0/0 → IGW

- EC2 Instance (Amazon Linux 2) launched in Public Subnet

- Security Group inbound rules:

- Port 22 (SSH) → your IP

- Port 80 (HTTP) → Anywhere (0.0.0.0/0)

### ⚙️ Connect to EC2 Instance

- Open MobaXterm

- Click Session → SSH

#### Enter:

- Remote host: your EC2 public IP (e.g., 43.204.11.39)

- Username: ec2-user

- Private key: your .pem file

- Connect — you should see a prompt like:
`````
[ec2-user@ip-10-0-1-102 ~]$
`````

Once logged in, switch to root user:
```
sudo su
```

You’ll now see a prompt like:
```
[root@ip-10-0-1-102 ~]#
```
Then cd / you’ll now see a prompt like:
```
[root@ip-10-0-1-102 /]# 
```
### 🏗️ Install and Configure Apache Web Server

Run these commands step-by-step:

#### Update system packages
```
yum update -y
```
#### Install Apache (HTTP server)
```
yum install httpd -y
```
#### Navigate to website directory
```
cd /var/www/html
```
#### List all in directory
```
ls
```
#### to check where we are
```
pwd
```
#### Create an index.html file
```
touch index.html
```
#### To enable file edit and save and quit
Insert: `i` , quit: `qa` , Save and Quit: `wq`

#### Edit the file (you can also use nano or vim)

```
vim index.html
```

#### Inside the file, add:
```
<h1>Hello World</h1>
```
#### To check inside the file
```
cat index.html
```


Then save and exit.

## ▶️ Start and Enable Apache Service
#### Start Apache service
```
systemctl start httpd
```
#### Enable Apache to start automatically on reboot

```
systemctl enable httpd
```
#### Check status
```
systemctl status httpd
```

#### Stop 
```
systemctl status httpd

```

### 🌐 Verify Website Access

Open your browser and go to:

- 👉 `http://<your-ec2-public-ip>`

#### Example:
```
http://43.204.11.39/
```

You should see:
```
Hello World
```
---
Follow me on LinkedIn: [Manu HD](https://www.linkedin.com/in/manu-hd-a07090158/)


