# Configure Service / Automated Startup  

⚠ **Important:** If you are using a **virtual environment**, refer to this guide:  
[Error: Externally Managed Environment – venv](https://github.com/philippoo66/optolink-splitter/wiki/510-error:-externally%E2%80%90managed%E2%80%90environment-%E2%80%90%E2%80%90-venv#if-you-like-to-start-optolink-splitter-as-a-service).  

---

## Running `optolinkvs2_switch` as a Service  

To run `optolinkvs2_switch.py` automatically as a **systemd service**, follow these steps:

### 1️⃣ Create a Service File  

Open a terminal and execute:  
```bash
sudo nano /etc/systemd/system/optolinkvs2_switch.service
```

Paste the following content into the file **(adjust paths and user if necessary!):**  
```
[Unit]
Description=OptolinkVS2 Switch Service
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/pi/optolink-splitter/optolinkvs2_switch.py
WorkingDirectory=/home/pi/optolink-splitter/
Restart=always
RestartSec=3
User=pi
# To output logs directly to the terminal:
#StandardOutput=tty
#StandardError=tty

[Install]
WantedBy=multi-user.target
```

💡 **Need an extra delay?**  
If your system needs to wait for a **Wi-Fi connection**, add this line under `[Service]`:  
```
ExecStartPre=/bin/sleep 30
```

Save the file and exit!

---

### 2️⃣ Reload Systemd Configuration  

```bash
sudo systemctl daemon-reload
```

---

### 3️⃣ Start the Service  

```bash
sudo systemctl start optolinkvs2_switch
```

---

### 4️⃣ Manage the Service  

**Stop the service:**  
```bash
sudo systemctl stop optolinkvs2_switch
```

**Restart the service** (e.g., after modifying `settings.ini`):  
```bash
sudo systemctl restart optolinkvs2_switch
```

**Check the service status:**  
```bash
sudo systemctl status optolinkvs2_switch
```

---

## Enable Service on Boot  

To start `optolinkvs2_switch` **automatically at system startup**, run:  
```bash
sudo systemctl enable optolinkvs2_switch
```

---

## Disable Autostart  

To **disable automatic startup**, run:  
```bash
sudo systemctl disable optolinkvs2_switch
```

---

## View Service Logs  

To check logs for debugging:  
```bash
journalctl -u optolinkvs2_switch.service
```
To **continuously watch logs** in real-time:  
```bash
journalctl -u optolinkvs2_switch.service -f
```