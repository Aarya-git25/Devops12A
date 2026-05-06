# Devops12A
Nagios Monitoring
Got it — I’ll convert your PDF into a **clean, professional GitHub README-style experiment** with proper structure, commands, and formatting.

---

# 🚀 DevOps Experiment 12

## Deployment of Nagios Monitoring Tool on AWS EC2

---

## 📌 Objective

To install and configure **Nagios Core** on an AWS EC2 instance for system monitoring.

---

## 🛠️ Prerequisites

* AWS account
* Basic knowledge of Linux commands
* SSH client (Command Prompt / Terminal)
* Key pair (.pem file)

---

## ☁️ Step 1: Launch EC2 Instance

1. Go to AWS Console → EC2 → Launch Instance
2. Configure instance:

   * **Name**: Any name
   * **AMI**: Amazon Linux
   * **Instance Type**: t2.micro (Free Tier)
   * **Key Pair**: Create & download `.pem` file
   * **Security Group Rules**:

| Type | Port | Source    |
| ---- | ---- | --------- |
| SSH  | 22   | 0.0.0.0/0 |
| HTTP | 80   | 0.0.0.0/0 |

3. Click **Launch Instance**

---

## 🔑 Step 2: Connect to EC2 via SSH

Open terminal in the folder containing your `.pem` file and run:

```bash
ssh -i <your-key.pem> ec2-user@<PUBLIC_IP>
```

### ⚠️ Troubleshooting:

* Check `.pem` path
* Ensure port 22 is open in Security Group

---

## 🔄 Step 3: Update System

```bash
sudo yum update -y
# OR
sudo dnf update -y
```

---

## 📦 Step 4: Install Required Packages

```bash
sudo yum install -y httpd php gcc glibc glibc-common wget unzip
```

---

## 👤 Step 5: Create Nagios User

```bash
sudo useradd nagios
sudo groupadd nagcmd
sudo usermod -a -G nagcmd nagios
sudo usermod -a -G nagcmd apache
```

---

## 📥 Step 6: Download Nagios

```bash
cd /tmp
wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.4.6.tar.gz
tar -xvf nagios-4.4.6.tar.gz
cd nagios-4.4.6
```

---

## ⚙️ Step 7: Compile & Install Nagios

```bash
./configure
make all
sudo make install
sudo make install-init
sudo make install-commandmode
sudo make install-config
sudo make install-webconf
```

---

## 🔐 Step 8: Create Web Login

```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```

(Set your password)

---

## 🔌 Step 9: Install Nagios Plugins

```bash
cd /tmp
wget https://nagios-plugins.org/download/nagios-plugins-2.3.3.tar.gz
tar -xvf nagios-plugins-2.3.3.tar.gz
cd nagios-plugins-2.3.3

./configure
make
sudo make install
```

---

## ▶️ Step 10: Start Services

```bash
sudo systemctl start httpd
sudo systemctl enable httpd

sudo systemctl start nagios
sudo systemctl enable nagios
```

---

## 🌐 Step 11: Access Nagios Dashboard

Open browser:

```
http://<PUBLIC_IP>/nagios
```

### ⚠️ If site not opening:

* Add HTTP (Port 80) in Security Group
* Restart Apache:

```bash
sudo systemctl restart httpd
```

---

## 🔧 Step 12: Fix Dashboard Issues

If dashboard is empty:

```bash
sudo systemctl restart nagios
sudo systemctl restart httpd
```

Check configuration:

```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

✅ Expected output:

```
Total Errors: 0
```

---

## ✅ Step 13: Final Verification

* Open: `http://<PUBLIC_IP>/nagios`
* Login:

  * **Username**: nagiosadmin
  * **Password**: (your password)

Check:

* Hosts tab
* Services tab

---

## 📊 Expected Output

Nagios dashboard showing:

* System health
* Active services
* Host monitoring status

---

