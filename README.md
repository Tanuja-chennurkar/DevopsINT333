# INT333 - DevOps & Advanced Configuration Management 🚀

<div align="center">

![DevOps](https://img.shields.io/badge/DevOps-Advanced%20Configuration-blue?style=for-the-badge&logo=devops)
![Puppet](https://img.shields.io/badge/Puppet-8.x-orange?style=for-the-badge&logo=puppet)
![Nagios](https://img.shields.io/badge/Nagios-4.5.9-green?style=for-the-badge&logo=nagios)
![Terraform](https://img.shields.io/badge/Terraform-v1.17.1-purple?style=for-the-badge&logo=terraform)
![Ansible](https://img.shields.io/badge/Ansible-Core%202.20-red?style=for-the-badge&logo=ansible)

**A complete hands-on practical repository covering Puppet, Nagios, Terraform, and Ansible for B.Tech CSE (4th Year) — INT333**

[![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=flat&logo=github)](https://github.com/Purnatejeshwarareddyb/INT333-DEVOPS-ADVANCE-CONFIGURATION-MANAGEMENT)

</div>

---

## 📚 Table of Contents

1. [Overview & Architecture](#-overview--architecture)
2. [Environment Setup](#-environment-setup)
3. [Part 1: Puppet — Agent & Master Setup](#-part-1-puppet--agent--master-setup)
4. [Part 2: Puppet — Module, Hiera & ERB Templates](#-part-2-puppet--module-hiera--erb-templates)
5. [Part 3: Puppet — Resource Management & Notifications](#-part-3-puppet--resource-management--notifications)
6. [Part 4: Nagios — Installation & Core Configuration](#-part-4-nagios--installation--core-configuration)
7. [Part 5: Nagios — Email Alerts & Second Host](#-part-5-nagios--email-alerts--second-host)
8. [Part 6: Nagios — AWS EC2 Agentless Monitoring](#-part-6-nagios--aws-ec2-agentless-monitoring)
9. [Part 7: Terraform — Installation & Basic Usage](#-part-7-terraform--installation--basic-usage)
10. [Part 8: Ansible — Installation & Practical Labs](#-part-8-ansible--installation--practical-labs)
11. [Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)
12. [Repository Structure](#-repository-structure)
13. [Troubleshooting Matrix](#-troubleshooting-matrix)

---

## 🎯 Overview & Architecture

This repository documents the complete practical journey of **INT333 DevOps & Advanced Configuration Management**, covering four major DevOps tools:

| Tool | Purpose | Version Used |
|------|---------|-------------|
| **Puppet** | Configuration Management | Server 8.7.0 / Agent 8.10.0 |
| **Nagios** | Continuous Monitoring & Alerting | Nagios Core 4.5.9 |
| **Terraform** | Infrastructure as Code (IaC) | v1.17.1 |
| **Ansible** | Agentless Automation | Core 2.20.1 |

### 🏗️ High-Level Architecture

```mermaid
graph TB
    subgraph HOST["🖥️ Windows Host Machine"]
        WIN["Windows 11<br/>Host-Only: 192.168.56.1"]
    end
    
    subgraph VBOX["📦 Oracle VirtualBox"]
        subgraph MASTER["🐧 Ubuntu 26.04 LTS VM"]
            PM["Puppet Master<br/>Hostname: puppetmaster<br/>IP: 192.168.56.101<br/>Port: 8140"]
            NA["Nagios Core 4.5.9<br/>Dashboard: :80/:443"]
            TF["Terraform v1.17.1"]
            AN["Ansible Core 2.20.1"]
        end
    end
    
    subgraph AGENT["💻 Windows Agent"]
        PA["Puppet Agent 8.10.0<br/>Certname: desktop-7mq1kll.lpu.com"]
    end
    
    subgraph CLOUD["☁️ AWS Cloud"]
        EC2["EC2 Instance: Mantri<br/>172.31.3.91"]
    end
    
    WIN -->|"SSH/HTTP"| MASTER
    PM -->|"TCP 8140"| PA
    NA -.->|"Agentless Check"| EC2
    NA -->|"Gmail SMTP"| GMAIL["📧 Gmail Alerts<br/>tejab6900@gmail.com"]
    PA -->|"Catalog Request"| PM
    
    style PM fill:#4a90d9,color:#fff
    style NA fill:#2ecc71,color:#fff
    style TF fill:#9b59b6,color:#fff
    style AN fill:#e74c3c,color:#fff
    style PA fill:#f39c12,color:#fff
```

---

## ⚙️ Environment Setup

### VirtualBox Network Configuration

| Setting | Windows Host | Ubuntu VM |
|---------|-------------|-----------|
| **Host-Only Adapter** | 192.168.56.1 | 192.168.56.101 |
| **NAT Adapter** | — | 10.0.2.15 |
| **Hostname** | DESKTOP-7MQ1KLL | puppetmaster |

### 🔧 Pre-Flight Checks (Ubuntu)

```bash
# 1. Verify network
ping -c 4 google.com
ip addr | grep 192.168.56

# 2. Set hostname
sudo hostnamectl set-hostname puppetmaster
sudo nano /etc/hosts
# Add: 192.168.56.101  puppetmaster

# 3. Verify time sync (critical for Puppet SSL)
date
timedatectl
sudo systemctl status chrony

# 4. Install Java (Puppet Server requirement)
java --version
sudo apt install openjdk-17-jre-headless -y
```

---

## 🎭 Part 1: Puppet — Agent & Master Setup

### 📋 Prerequisites

| Component | Specification |
|-----------|--------------|
| Puppet Master | Ubuntu 26.04 LTS (VirtualBox) |
| Puppet Server | 8.7.0 |
| Puppet Agent | Windows 11 64-bit, 8.10.0 |
| Master Hostname | `puppetmaster` |
| Master IP | `192.168.56.101` |
| Server Port | `8140` |
| Windows Certname | `desktop-7mq1kll.lpu.com` |

### 🔄 Puppet Master-Agent Communication Flow

```mermaid
sequenceDiagram
    participant WA as Windows Agent
    participant PM as Puppet Master
    participant CA as CA Server
    
    WA->>PM: 1. Request certificate
    PM->>CA: 2. Generate cert request
    CA-->>PM: 3. Pending cert
    PM-->>WA: 4. Cert pending
    
    Note over PM: Admin signs cert<br/>sudo puppetserver ca sign
    
    WA->>PM: 5. Request catalog (port 8140)
    PM->>PM: 6. Compile catalog
    PM-->>WA: 7. Send catalog
    WA->>WA: 8. Apply configuration
    WA-->>PM: 9. Report status
```

### 🛠️ Master Setup (Ubuntu)

```bash
# ─── Step 1: Install Puppet 8 Repository ───
sudo dpkg -i puppet8-release-jammy.deb
sudo apt update
apt-cache policy puppetserver

# ─── Step 2: Install Puppet Server ───
sudo apt install puppetserver -y
puppetserver -v
# Expected: puppetserver version: 8.7.0

# ─── Step 3: Configure Puppet Master ───
sudo nano /etc/puppet/puppet.conf
```

```ini
[main]
server=puppetmaster
environment=production
```

```bash
# ─── Step 4: Verify Configuration ───
sudo puppet config print server --section main
sudo puppet config print environment --section main
sudo puppet config print certname --section server

# ─── Step 5: Start & Enable Service ───
sudo systemctl enable --now puppetserver
sudo systemctl status puppetserver

# ─── Step 6: Verify Port 8140 ───
sudo ss -lntp | grep 8140
curl -k https://puppetmaster:8140/status/v1/simple
# Expected: running
```

### 🛠️ Agent Setup (Windows)

```powershell
# ─── Run PowerShell as Administrator ───

# Step 1: Network check
ping 192.168.56.101
Test-NetConnection puppetmaster -Port 8140

# Step 2: Add hosts file entry
notepad C:\Windows\System32\drivers\etc\hosts
# Add: 192.168.56.101    puppetmaster

# Step 3: Install Puppet Agent MSI
# File: puppet-agent-8.10.0-x64.msi
# Install location: C:\Program Files\Puppet Labs\Puppet\
# Puppet Server: puppetmaster

# Step 4: Verify installation
puppet --version          # 8.10.0
puppet config print server # puppetmaster
puppet config print certname # desktop-7mq1kll.lpu.com
puppet config print environment # production
Get-Service puppet        # Status: Running

# Step 5: First agent run
puppet agent -t
```

### ✅ Successful Agent Run Output

```text
Info: Using environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Notice: Requesting catalog from puppetmaster:8140 (192.168.56.101)
Notice: Catalog compiled by puppetmaster
Info: Caching catalog for desktop-7mq1kll.lpu.com
Info: Applying configuration version '...'
Notice: Applied catalog in 0.04 seconds
```

### 🔐 Certificate Management

```bash
# On Ubuntu Master:
# List pending certificate requests
sudo puppetserver ca list

# List all signed certificates
sudo puppetserver ca list --all

# Sign a genuinely pending request
sudo puppetserver ca sign --certname desktop-7mq1kll.lpu.com
```

> **⚠️ Important:** Only sign a certificate when it appears in the pending list. If "No certificates to list", check `ca list --all` to see if already signed.

---

## 📦 Part 2: Puppet — Module, Hiera & ERB Templates

### 🎯 Objective
Deploy a dynamic **Company Employee Portal** using Puppet Module + Hiera + Facter + ERB + Apache2.

### 📐 Architecture Flow

```mermaid
flowchart LR
    subgraph HIERA["📊 Hiera Data"]
        H1["common.yaml<br/>portal_name<br/>department<br/>company_message"]
    end
    
    subgraph FACTS["🔍 Facter"]
        F1["networking.hostname<br/>networking.ip<br/>os.name"]
    end
    
    subgraph PUPPET["🎭 Puppet"]
        M["employee_portal<br/>module"]
        ERB["index.html.erb<br/>template"]
    end
    
    subgraph APACHE["🌐 Apache2"]
        WEB["/var/www/html/<br/>employee_portal/"]
    end
    
    H1 -->|"lookup()"| M
    F1 -->|"$facts[]"| M
    M -->|"template()"| ERB
    ERB -->|"Deploy"| WEB
    WEB -->|"Serves"| BROWSER["🖥️ Browser<br/>http://localhost/<br/>employee_portal/"]
    
    style H1 fill:#f1c40f
    style F1 fill:#3498db,color:#fff
    style M fill:#e67e22,color:#fff
    style WEB fill:#2ecc71,color:#fff
```

### 📁 Directory Structure

```text
/etc/puppet/
├── hiera.yaml
└── code/
    └── environments/
        └── production/
            ├── data/
            │   └── common.yaml
            ├── manifests/
            │   └── site.pp
            └── modules/
                └── employee_portal/
                    ├── manifests/
                    │   └── init.pp
                    └── templates/
                        └── index.html.erb
```

### 🛠️ Step-by-Step Implementation

```bash
# ─── Step 1: Create module directories ───
cd /etc/puppet/code/environments/production/modules
sudo mkdir -p employee_portal/{manifests,templates}

# ─── Step 2: Create Hiera data directory ───
cd /etc/puppet/code/environments/production
sudo mkdir -p data

# ─── Step 3: Create Hiera data file ───
sudo nano data/common.yaml
```

```yaml
portal_name: "Company Employee Information Portal"
department: "Information Technology"
company_message: "Welcome to the Company Employee Portal"
```

```bash
# ─── Step 4: Configure Hiera ───
sudo nano /etc/puppet/hiera.yaml
```

```yaml
---
version: 5

defaults:
  datadir: /etc/puppet/code/environments/%{environment}/data
  data_hash: yaml_data

hierarchy:
  - name: Common
    path: common.yaml
```

```bash
# ─── Step 5: Create init.pp (main manifest) ───
sudo nano /etc/puppet/code/environments/production/modules/employee_portal/manifests/init.pp
```

```puppet
class employee_portal {

  $portal_name = lookup('portal_name')
  $department = lookup('department')
  $company_message = lookup('company_message')

  $hostname = $facts['networking']['hostname']
  $ipaddress = $facts['networking']['ip']
  $os = $facts['os']['name']

  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure  => running,
    enable  => true,
    require => Package['apache2'],
  }

  file { '/var/www/html/employee_portal':
    ensure  => directory,
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0755',
    require => Package['apache2'],
  }

  file { '/var/www/html/employee_portal/index.html':
    ensure  => file,
    content => template('employee_portal/index.html.erb'),
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
    require => File['/var/www/html/employee_portal'],
  }

}
```

```bash
# ─── Step 6: Create ERB template ───
sudo nano /etc/puppet/code/environments/production/modules/employee_portal/templates/index.html.erb
```

```erb
<!DOCTYPE html>
<html>
<head>
    <title><%= @portal_name %></title>
</head>
<body>
<h1><%= @company_message %></h1>
<h2><%= @portal_name %></h2>
<p>
    <strong>Department:</strong>
    <%= @department %>
</p>
<p>
    <strong>Hostname:</strong>
    <%= @hostname %>
</p>
<p>
    <strong>IP Address:</strong>
    <%= @ipaddress %>
</p>
<p>
    <strong>Operating System:</strong>
    <%= @os %>
</p>
<p>
    This portal is deployed automatically using Puppet.
</p>
</body>
</html>
```

```bash
# ─── Step 7: Create site.pp (entry point) ───
sudo nano /etc/puppet/code/environments/production/manifests/site.pp
```

```puppet
include employee_portal
```

```bash
# ─── Step 8: Validate everything ───
sudo puppet parser validate /etc/puppet/code/environments/production/manifests/site.pp
sudo puppet parser validate /etc/puppet/code/environments/production/modules/employee_portal/manifests/init.pp

# ─── Step 9: Test Hiera lookups ───
sudo puppet lookup portal_name --environment production
sudo puppet lookup department --environment production
sudo puppet lookup company_message --environment production

# ─── Step 10: Test Facter ───
facter networking.hostname
facter networking.ip
facter os.name

# ─── Step 11: Apply the catalog ───
sudo puppet agent --test
```

### ✅ Expected Result

Open browser: `http://localhost/employee_portal/`

| Field | Value |
|-------|-------|
| Portal Name | Company Employee Information Portal |
| Welcome Message | Welcome to the Company Employee Portal |
| Department | Information Technology |
| Hostname | puppetmaster |
| IP Address | 10.0.2.15 |
| OS | Ubuntu |

> **💡 Key Learning:** `@variable` in ERB = Puppet class variable. `$facts[]` = Facter system data. `lookup()` = Hiera data access.

---

## 🔔 Part 3: Puppet — Resource Management & Notifications

### 🎯 Objective
Demonstrate resource relationships, `notify` resource, and **idempotent behavior**.

### 📐 Resource Dependency Graph

```mermaid
graph LR
    D["📁 File: /home/vboxuser/myapp<br/>ensure => directory"] -->|require| F["📄 File: config.txt<br/>content => Port=8080"]
    F -->|require| N["🔔 Notify: Done<br/>message => Configuration applied"]
    
    style D fill:#3498db,color:#fff
    style F fill:#2ecc71,color:#fff
    style N fill:#e74c3c,color:#fff
```

### 🛠️ Manifest

```bash
sudo nano /etc/puppet/practical4.pp
```

```puppet
file { '/home/vboxuser/myapp':
  ensure => directory,
}

file { '/home/vboxuser/myapp/config.txt':
  ensure  => file,
  content => "Port=8080\n",
  require => File['/home/vboxuser/myapp'],
}

notify { 'Done':
  message => 'Configuration applied successfully.',
  require => File['/home/vboxuser/myapp/config.txt'],
}
```

### 🔄 Idempotency Demonstration

| Run | Change Made | Puppet Output |
|-----|------------|---------------|
| **1st** | Initial creation | `File[/home/vboxuser/myapp]: created`<br>`File[config.txt]: defined content`<br>`Notify[Done]: defined message` |
| **2nd** | None | Only `Notify[Done]` fires. **No file changes.** |
| **3rd** | Change Port 8080 → 9090 | `File[config.txt]: content changed`<br>`Notify[Done]: fires` |
| **4th** | None | Only `Notify[Done]` fires. **No file changes.** |

### ✅ Verification

```bash
# Check created files
cat /home/vboxuser/myapp/config.txt
# Output: Port=8080

# Modify and re-apply
sudo nano /etc/puppet/practical4.pp  # Change to Port=9090
sudo puppet apply /etc/puppet/practical4.pp
cat /home/vboxuser/myapp/config.txt
# Output: Port=9090

# Re-apply unchanged
sudo puppet apply /etc/puppet/practical4.pp
# Observe: No "content changed" line = IDEMPOTENT ✓
```

---

## 📊 Part 4: Nagios — Installation & Core Configuration

### 🎯 Objective
Install Nagios Core 4.5.9 on Ubuntu VM and monitor localhost services.

### 📐 Nagios Architecture

```mermaid
flowchart TB
    subgraph SERVER["🖥️ Nagios Server (192.168.56.101)"]
        CORE["⚙️ Nagios Core 4.5.9<br/>Daemon"]
        WEB["🌐 Web Interface<br/>Apache/Nginx + PHP"]
        PLUG["🔌 Plugins<br/>/usr/lib/nagios/plugins/"]
        CFG["📁 Config<br/>/usr/local/nagios/etc/"]
    end
    
    subgraph MONITORED["🎯 Monitored Targets"]
        LH["localhost<br/>Host UP"]
        S2["server2<br/>Host UP"]
        SVC["Services:<br/>• Current Load<br/>• Current Users<br/>• HTTP<br/>• PING<br/>• Root Partition<br/>• Total Processes<br/>• SSH<br/>• Swap Usage"]
    end
    
    subgraph ALERTS["📧 Alerts"]
        MAIL["Postfix SMTP"]
        GMAIL["Gmail<br/>tejab6900@gmail.com"]
    end
    
    CORE -->|"Schedules checks"| PLUG
    PLUG -->|"Checks"| LH
    PLUG -->|"Checks"| S2
    PLUG -->|"Reports"| CORE
    CORE -->|"Displays"| WEB
    CORE -->|"Triggers"| MAIL
    MAIL -->|"Relays"| GMAIL
    
    style CORE fill:#2ecc71,color:#fff
    style PLUG fill:#f39c12,color:#fff
    style GMAIL fill:#e74c3c,color:#fff
```

### 🛠️ Installation Commands

```bash
# ─── Step 1: Update & Install Dependencies ───
sudo apt update
sudo apt install -y apache2 php libapache2-mod-php build-essential \
  unzip wget openssl autoconf gcc libc6 make libgd-dev libssl-dev

# ─── Step 2: Download & Extract Nagios ───
cd ~
wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.5.9.tar.gz
tar -xzf nagios-4.5.9.tar.gz
cd nagios-4.5.9

# ─── Step 3: Configure & Compile ───
./configure --with-httpd-conf=/etc/apache2/sites-enabled
make all

# ─── Step 4: Create Users & Install ───
sudo make install-groups-users
sudo usermod -aG nagios www-data
sudo make install
sudo make install-daemoninit
sudo make install-commandmode
sudo make install-config
sudo make install-webconf

# ─── Step 5: Enable Apache CGI ───
sudo a2enmod cgi
sudo systemctl restart apache2

# ─── Step 6: Create Web Login ───
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
# Enter and confirm password

# ─── Step 7: Install Monitoring Plugins ───
sudo apt install -y monitoring-plugins

# ─── Step 8: Configure Plugin Path ───
sudo sed -i 's|^\$USER1\$=.*|\$USER1$=/usr/lib/nagios/plugins|' /usr/local/nagios/etc/resource.cfg

# ─── Step 9: Validate & Start ───
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
# Expected: Total Warnings: 0, Total Errors: 0

sudo systemctl start nagios
sudo systemctl status nagios --no-pager
# Expected: Active: active (running)
```

### 🌐 Access Dashboard

| URL | Credentials |
|-----|-------------|
| `http://192.168.56.101/nagios/` | Username: `nagiosadmin`<br>Password: (set during `htpasswd`) |

### 🔧 Service Status Fixes

| Issue | Fix | Command |
|-------|-----|---------|
| **SSH RED** | Install SSH server | `sudo apt install -y openssh-server`<br>`sudo systemctl enable --now ssh` |
| **Swap RED** | Create 2GB swap | `sudo fallocate -l 2G /swapfile`<br>`sudo chmod 600 /swapfile`<br>`sudo mkswap /swapfile`<br>`sudo swapon /swapfile`<br>`echo '/swapfile none swap sw 0 0' \| sudo tee -a /etc/fstab` |

### ✅ Final Monitoring Status

| Service | Status |
|---------|--------|
| Current Load | 🟢 OK |
| Current Users | 🟢 OK |
| HTTP | 🟢 OK |
| PING | 🟢 OK |
| Root Partition | 🟢 OK |
| Total Processes | 🟢 OK |
| SSH | 🟢 OK |
| Swap Usage | 🟢 OK |

---

## 📧 Part 5: Nagios — Email Alerts & Second Host

### 📧 Gmail SMTP via Postfix

```mermaid
flowchart LR
    NAG["Nagios Core<br/>notification command"] -->|"notify-service-by-email"| MAIL["/usr/bin/mail"]
    MAIL -->|"Relay"| POSTFIX["Postfix<br/>SMTP Client"]
    POSTFIX -->|"Port 587 TLS"| GMAIL["smtp.gmail.com"]
    GMAIL -->|"Delivers"| INBOX["📥 Recipient Inbox<br/>tejab6900@gmail.com"]
    
    style NAG fill:#2ecc71,color:#fff
    style GMAIL fill:#e74c3c,color:#fff
```

### 🛠️ Postfix Configuration

```bash
# ─── Step 1: Install packages ───
sudo apt install postfix mailutils libsasl2-modules ca-certificates -y

# ─── Step 2: Create Gmail credentials ───
sudo nano /etc/postfix/sasl_passwd
```

```text
[smtp.gmail.com]:587 tejab6900@gmail.com:ACTUAL_APP_PASSWORD
```

```bash
# ─── Step 3: Protect & compile credentials ───
sudo chmod 600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd

# ─── Step 4: Configure Postfix ───
sudo postconf -e "relayhost = [smtp.gmail.com]:587"
sudo postconf -e "smtp_sasl_auth_enable = yes"
sudo postconf -e "smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd"
sudo postconf -e "smtp_sasl_security_options = noanonymous"
sudo postconf -e "smtp_use_tls = yes"
sudo postconf -e "smtp_tls_security_level = encrypt"
sudo postconf -e "smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt"

# ─── Step 5: Restart & Test ───
sudo systemctl restart postfix
echo "Nagios email test" | mail -s "Nagios Test Email" tejab6900@gmail.com
sudo tail -n 50 /var/log/mail.log
# Look for: status=sent
```

### 👤 Nagios Contact Configuration

```bash
sudo nano /usr/local/nagios/etc/objects/alerts.cfg
```

```text
define contact {
    contact_name                    teja
    alias                           Teja Email Alert
    email                           tejab6900@gmail.com
    host_notification_period        24x7
    service_notification_period     24x7
    host_notification_options       d,u,r
    service_notification_options    w,u,c,r
    host_notification_commands      notify-host-by-email
    service_notification_commands   notify-service-by-email
}

define contactgroup {
    contactgroup_name               nagios-admins
    alias                           Nagios Administrators
    members                          teja
}
```

```bash
# Add to nagios.cfg
sudo nano /usr/local/nagios/etc/nagios.cfg
# Add: cfg_file=/usr/local/nagios/etc/objects/alerts.cfg
```

### 🖥️ Second Linux Host (server2.cfg)

```bash
sudo nano /usr/local/nagios/etc/objects/server2.cfg
```

```text
define host {
    use                     linux-server
    host_name               server2
    alias                   Second Linux Server
    address                 192.168.56.101
    max_check_attempts      5
    check_period            24x7
    notification_interval   30
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               server2
    service_description     PING
    check_command           check_ping!100.0,20%!500.0,60%
}
```

```bash
# Add to nagios.cfg
sudo nano /usr/local/nagios/etc/nagios.cfg
# Add: cfg_file=/usr/local/nagios/etc/objects/server2.cfg

# Validate & restart
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

### 🧪 Failure & Recovery Demonstration

```mermaid
stateDiagram-v2
    [*] --> OK: Normal
    OK --> SOFT_CRITICAL: Stop Apache/Nginx
    SOFT_CRITICAL --> HARD_CRITICAL: Retries exhausted
    HARD_CRITICAL --> ALERT_SENT: Email notification
    ALERT_SENT --> OK: Restore service
    OK --> RECOVERY_SENT: Recovery email
    
    note right of HARD_CRITICAL
        max_check_attempts = 3
        retry_interval = 1
    end note
```

```bash
# ─── Create Failure ───
sudo systemctl stop nginx  # or apache2

# ─── Watch Nagios detect ───
sudo grep -E "HTTP|CRITICAL" /usr/local/nagios/var/nagios.log | tail -20
# Output:
# teja;HTTP;CRITICAL;SOFT;1
# teja;HTTP;CRITICAL;SOFT;2
# teja;HTTP;CRITICAL;HARD;3
# SERVICE NOTIFICATION: teja;teja;HTTP;CRITICAL;notify-service-by-email

# ─── Restore ───
sudo systemctl start nginx
# Nagios sends RECOVERY notification
```

### 📧 Sample Email Alert

```text
***** Nagios *****

Notification Type: PROBLEM
Service: HTTP
Host: teja
Address: 192.168.56.101
State: CRITICAL
Date/Time: Thu Sep 16 11:12:11 UTC 2026
Additional Info:
HTTP CRITICAL - Unable to open TCP socket
```

---

## ☁️ Part 6: Nagios — AWS EC2 Agentless Monitoring

> **🎓 Faculty Note:** This is the **AWS-adapted** version of the practical. For the **Ubuntu VM adaptation**, see [Part 5](#-part-5-nagios--email-alerts--second-host).

### 📐 Agentless Monitoring Architecture

```mermaid
flowchart LR
    subgraph AWS["☁️ AWS Cloud"]
        EC2["EC2 Instance: Mantri<br/>Private IP: 172.31.3.91<br/>Services: SSH, HTTP, HTTPS"]
        SG["🔒 Security Group<br/>Allow: 22, 80, 443, 8080"]
    end
    
    subgraph NAGIOS["🖥️ Nagios Server"]
        CHECK["Agentless Checks<br/>check_ssh<br/>check_http<br/>check_tcp"]
    end
    
    CHECK -->|"TCP 22"| EC2
    CHECK -->|"TCP 80/443"| EC2
    SG -.->|"Controls"| EC2
    CHECK -->|"No agent installed"| EC2
```

### ⚠️ Agentless Limitation

| Can Monitor | Cannot Monitor (without agent) |
|------------|-------------------------------|
| ✅ SSH availability | ❌ Remote CPU usage |
| ✅ HTTP/HTTPS response | ❌ Remote RAM usage |
| ✅ TCP port listening | ❌ Remote filesystem usage |
| ✅ SSL certificate expiry | ❌ Remote process count |

> **💡 Use AWS CloudWatch** for EC2 resource metrics without a Nagios agent.

### 🛠️ Mantri Host Configuration

```bash
sudo nano /usr/local/nagios/etc/objects/mantri.cfg
```

```text
define host {
    use                     linux-server
    host_name               Mantri
    alias                   Mantri AWS Server
    address                 172.31.3.91
    max_check_attempts      3
    check_period            24x7
    notification_interval   30
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               Mantri
    service_description     SSH
    check_command           check_ssh
    check_interval          5
    retry_interval          1
    max_check_attempts      3
}

define service {
    use                     generic-service
    host_name               Mantri
    service_description     HTTP
    check_command           check_http
    check_interval          5
    retry_interval          1
    max_check_attempts      3
}

define service {
    use                     generic-service
    host_name               Mantri
    service_description     HTTPS
    check_command           check_http!-S
}

define service {
    use                     generic-service
    host_name               Mantri
    service_description     SSL Certificate
    check_command           check_http!-S!-C 30,14
    check_interval          60
}
```

### 📋 Expected Monitoring Lifecycle

| Stage | Action | Nagios State | Email |
|-------|--------|-------------|-------|
| 1 | All services running | OK | None |
| 2 | Stop Apache | CRITICAL: HTTP | Problem alert |
| 3 | Restore Apache | OK / Recovery | Recovery alert |

---

## 🏗️ Part 7: Terraform — Installation & Basic Usage

### 🎯 Objective
Install Terraform in Ubuntu VM and manage local resources.

### 🛠️ Installation

```bash
# ─── Step 1: Update & Install Dependencies ───
sudo apt update && sudo apt upgrade -y
sudo apt install -y wget gpg git curl unzip nano

# ─── Step 2: Add HashiCorp GPG Key ───
wget -O - https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# ─── Step 3: Add Repository ───
echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

# ─── Step 4: Install Terraform ───
sudo apt update
sudo apt install -y terraform

# ─── Step 5: Verify ───
terraform version
# Expected: Terraform v1.17.1 on linux_amd64
```

### 📁 Practical 1: Basic Local File

```bash
mkdir -p ~/terraform-project
cd ~/terraform-project
nano main.tf
```

```hcl
terraform {
  required_version = ">= 1.0"
}

resource "local_file" "project_info" {
  filename = "${path.module}/project-info.txt"
  content  = "My first Terraform project is working!"
}
```

```bash
# ─── Initialize ───
terraform init

# ─── Format ───
terraform fmt

# ─── Validate ───
terraform validate
# Success! The configuration is valid.

# ─── Plan ───
terraform plan
# Plan: 1 to add, 0 to change, 0 to destroy.

# ─── Apply ───
terraform apply
# Type: yes
# Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

# ─── Verify ───
cat project-info.txt
# My first Terraform project is working!
```

### 📁 Practical 2: Variable-Based Personalized File

```hcl
variable "Purna" {
  type    = string
  default = "Student"
}

resource "local_file" "student" {
  filename = "${path.module}/student.txt"
  content  = "Hello ${var.Purna}, welcome to terraform practical 2."
}

output "file_path" {
  value = local_file.student.filename
}
```

```bash
# First apply (default = "Student")
terraform apply
cat student.txt
# Hello Student, welcome to terraform practical 2.

# Change default to "Teja"
# default = "Teja"
terraform apply
cat student.txt
# Hello Teja, welcome to terraform practical 2.

# Show output
terraform output file_path
# "./student.txt"
```

### ⚠️ Common Mistake

| Error | Cause | Fix |
|-------|-------|-----|
| `Reference to undeclared resource` | Output references wrong resource name | Ensure `local_file.student.filename` matches `resource "local_file" "student"` |
| Plans to create `local_file.Teja` | Renamed resource instead of changing variable | Keep resource name `"student"`, change only `default` value |

### 📄 .gitignore for Terraform

```gitignore
.terraform/
*.tfstate
*.tfstate.*
crash.log
crash.*.log
*.tfplan
```

---

## 🤖 Part 8: Ansible — Installation & Practical Labs

### 🎯 Objective
Install Ansible Core and run local playbooks.

### 🛠️ Installation

```bash
# ─── Step 1: Update ───
sudo apt update && sudo apt upgrade -y

# ─── Step 2: Install Dependencies ───
sudo apt install -y software-properties-common

# ─── Step 3: Add Ansible PPA ───
sudo add-apt-repository --yes --update ppa:ansible/ansible

# ─── Step 4: Install Ansible ───
sudo apt install -y ansible

# ─── Step 5: Verify ───
ansible --version
# Expected: ansible [core 2.20.1]
```

### 📁 Project Setup

```bash
mkdir -p ~/ansible-setup
cd ~/ansible-setup
mkdir -p inventory playbooks logs

# Create inventory
cat > inventory/hosts.ini <<'EOF'
[local]
localhost ansible_connection=local
EOF

# Create config
cat > ansible.cfg <<'EOF'
[defaults]
inventory = ./inventory/hosts.ini
host_key_checking = False
retry_files_enabled = False
interpreter_python = auto_silent
EOF

# Test connection
ansible all -m ping
```

### 📝 Practical 1: Hello World

```bash
cd ~/ansible_practical
nano inventory.ini
```

```ini
[local]
localhost ansible_connection=local
```

```bash
nano hello.yml
```

```yaml
---
- name: My first Ansible practical
  hosts: local
  gather_facts: no

  tasks:
    - name: Print hello world message
      ansible.builtin.debug:
        msg: "Hello world! This is my first Ansible practical."
```

```bash
# Syntax check
ansible-playbook -i inventory.ini hello.yml --syntax-check
# playbook: hello.yml

# Run
ansible-playbook -i inventory.ini hello.yml
# ok: [localhost] => {
#     "msg": "Hello world! This is my first Ansible practical."
# }
```

### 📝 Practical 2: Create Directory & Files

```yaml
---
- name: Practical 2 - Create Directory and Files
  hosts: local
  gather_facts: no

  vars:
    student_name: "Teja"
    base_dir: "/tmp/ansible_demo"

  tasks:
    - name: Create a directory
      ansible.builtin.file:
        path: "{{ base_dir }}"
        state: directory
        mode: '0755'

    - name: Create a file with content
      ansible.builtin.copy:
        dest: "{{ base_dir }}/welcome.txt"
        content: |
          Hello {{ student_name }}!
          This file was created using Ansible.
        mode: '0644'

    - name: Create an empty file
      ansible.builtin.file:
        path: "{{ base_dir }}/empty.txt"
        state: touch

    - name: Show a confirmation message
      ansible.builtin.debug:
        msg: "Files created successfully in {{ base_dir }}"
```

```bash
# Run
ansible-playbook -i inventory.ini files.yml

# Verify
ls -l /tmp/ansible_demo
cat /tmp/ansible_demo/welcome.txt
# Hello Teja!
# This file was created using Ansible.
```

### 🔄 Idempotency in Action

| Task | 1st Run | 2nd Run |
|------|---------|---------|
| Create directory | `changed` | `ok` |
| Create welcome.txt | `changed` | `ok` |
| Create empty.txt | `changed` | `changed`* |
| Show message | `ok` | `ok` |

> \*`state: touch` updates the timestamp every run — this is expected behavior for `touch`.

### 📊 Play Recap

```text
PLAY RECAP ************************************************
localhost : ok=4  changed=3  unreachable=0  failed=0  skipped=0
```

---

## 📋 Quick Reference Cheat Sheet

### 🎭 Puppet Commands

| Command | Purpose |
|---------|---------|
| `puppet agent -t` | Test agent run |
| `puppet config print server` | Show configured server |
| `puppetserver ca list` | List pending cert requests |
| `puppetserver ca sign --certname <name>` | Sign a certificate |
| `puppet parser validate <file>.pp` | Validate syntax |
| `puppet lookup <key> --environment production` | Test Hiera lookup |
| `facter <fact>` | Query system facts |

### 📊 Nagios Commands

| Command | Purpose |
|---------|---------|
| `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg` | Validate config |
| `systemctl restart nagios` | Restart service |
| `systemctl status nagios` | Check status |
| `tail -f /var/log/mail.log` | Watch email delivery |
| `grep "teja;HTTP" /usr/local/nagios/var/nagios.log` | Filter logs |

### 🏗️ Terraform Commands

| Command | Purpose |
|---------|---------|
| `terraform init` | Initialize project |
| `terraform fmt` | Format code |
| `terraform validate` | Validate syntax |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Tear down resources |
| `terraform output` | Show outputs |

### 🤖 Ansible Commands

| Command | Purpose |
|---------|---------|
| `ansible all -m ping` | Test connectivity |
| `ansible-playbook <file>.yml --syntax-check` | Validate playbook |
| `ansible-playbook <file>.yml` | Run playbook |
| `ansible-inventory --graph` | Show inventory structure |

---

## 📂 Repository Structure

```text
INT333-DEVOPS-ADVANCE-CONFIGURATION-MANAGEMENT/
│
├── 📁 Agent and master puppet setup/
│   └── Puppet_Installation_Agent_and_Master_Setup.txt
│
├── 📁 CA/
│   └── (Certificate authority files)
│
├── 📁 PRACTICEPUPPET/
│   └── practive question 1.txt
│
├── 📁 PUPPET MODULE AGENT AND MASTER/
│   ├── vboxuser puppetmaster.txt
│   ├── puppet module IN AGENT.txt
│   └── puppetmodule IN MASTER.txt
│
├── 📁 STEPS FOR PLATFORM HOSTING.../
│   └── STEPS FOR PLATFORM HOSTING USING Puppet Module.txt
│
├── 📁 nagious installation/
│   └── Nagios_Installation_Steps.txt
│
├── 📁 Complete_Nagios_Core_Practical.../
│   └── Complete_Nagios_Core_Practical_Command_Sheet_Ubuntu_VM.txt
│
├── 📁 email automate allert/
│   └── Nagios_Automatic_Email_Notification_Commands.txt
│
├── 📁 SECONDHOSTSETUP FOR NAGIOUS TESTING/
│   └── Nagios_Second_Linux_Host_Step_by_Step.txt
│
├── 📁 4112026question by other faculty/
│   └── for aws users AWS_EC2_Nagios_Agentless_Monitoring_Practical.docx
│
├── 📁 terraform instalation and 1 practice question/
│   ├── Installation_Steps_of_Terraform_in_Ubuntu_Using_VM.txt
│   └── Terraform_Practical_2_Daily_Notes.txt
│
├── 📁 ansable_instlation_steps/
│   └── ansable_vm_instalation_steps.txt
│
├── 📁 ansable_practic questions/
│   ├── ansable 2nd question in.txt
│   └── Ansible practice question_helloworld.txt
│
├── 📁 masterAgent complete setup with virtual machine/
│   └── masterAgent complete setup with virtual machine.txt
│
├── 📁 perform task steps wise in master as ubuntu vm and agettn as windowes/
│   └── (Screenshots)
│
├── 📄 README.md (this file)
└── 📄 Unit 3.pptx (Nagios theory slides)
```

---

## 🩺 Troubleshooting Matrix

| Symptom | Tool | Likely Cause | Fix |
|---------|------|-------------|-----|
| Agent cert pending | Puppet | Master not signed | `sudo puppetserver ca sign --certname <name>` |
| `Error 500: Failed to parse template` | Puppet | Wrong ERB variable syntax | Use `<%= @variable %>` not `<%= $variable %>` |
| `undefined method '[]' for nil` | Puppet | Wrong fact path | Use `$facts['networking']['hostname']` |
| Nagios `localhost` UP but services RED | Nagios | Missing plugins / service down | `apt install monitoring-plugins`; start service |
| Email not arriving | Nagios | Postfix auth failure | Check `/var/log/mail.log` for `status=sent` |
| `sudo: udo: command not found` | General | Typo | Use `sudo` |
| Terraform plans unwanted destroy | Terraform | State leftover from previous practice | Run `terraform destroy` first or accept removal |
| Ansible `changed` on every run | Ansible | `state: touch` updates timestamp | Use `creates:` parameter or accept |
| Apache port conflict | Nagios | Apache occupying port 80 | Stop Apache: `systemctl stop apache2`; use Nginx |

---

<div align="center">

### 🎓 Academic Information

**Course:** INT333 - DevOps & Advanced Configuration Management  
**Program:** B.Tech Computer Science & Engineering (4th Year)  
**Author:** [Purna Tejeshwar Reddy B](https://github.com/Purnatejeshwarareddyb)  
**Repository:** [INT333-DEVOPS-ADVANCE-CONFIGURATION-MANAGEMENT](https://github.com/Purnatejeshwarareddyb/INT333-DEVOPS-ADVANCE-CONFIGURATION-MANAGEMENT)

---

**⭐ If this repository helped you, consider giving it a star! ⭐**

*Last Updated: November 2026*

</div>
#   D e v o p s I N T 3 3 3  
 