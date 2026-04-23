# 🚀 Systemd Dummy Service (DevOps Practice Project)

## 📌 Overview
This project demonstrates how to create and manage a custom systemd service in Linux.  
It simulates a background application that runs continuously, generates logs, and is automatically managed by systemd.

---

## 🎯 Objectives
- Understand systemd service creation
- Run applications as background services
- Enable auto-start on system boot
- Implement automatic restart on failure
- Use environment variables for configuration
- Centralize logging using journalctl
- Apply security best practices (non-root user)

---

## ⚙️ Project Components

### 1. dummy.sh
A bash script that runs indefinitely and logs messages every 10 seconds.

```bash
#!/bin/bash

MESSAGE=${MESSAGE:-"Default Dummy Message"}

while true; do
  echo "$MESSAGE"
  sleep 10
done	
````

### 2. dummy.service
Systemd service configuration file:

[Unit]
Description=Dummy Service
After=network.target

[Service]
ExecStart=/usr/local/bin/dummy.sh
User=dummyuser
Group=dummyuser
Environment="MESSAGE=Hello from systemd service!"
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target

### 🚀 How to Use
Reload systemd
sudo systemctl daemon-reload

Start Service
sudo systemctl start dummy

Enable on Boot
sudo systemctl enable dummy

Check Status
sudo systemctl status dummy

View Logs
sudo journalctl -u dummy -f

🔁 Self-Healing Test

Kill the process:

sudo pkill -f dummy.sh

Expected result:

Service automatically restarts
New process ID is assigned
Logs continue without interruption

🔐 Security Best Practice

The service runs as a non-root user (dummyuser) to minimize system risk and follow the principle of least privilege.

📊 Key Learnings
Systemd service lifecycle management
Background service execution
Crash handling and restart policies
Logging and observability
Secure service configuration

💡 Conclusion

This project simulates real-world service management scenarios and provides a strong foundation for DevOps practices in Linux environments.

# Project Reference: 
https://roadmap.sh/projects/dummy-systemd-service