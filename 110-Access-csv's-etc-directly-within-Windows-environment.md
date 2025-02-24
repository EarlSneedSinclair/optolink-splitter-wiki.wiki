# Direct Windows/SMB Files Access (SMB)  
To access CSVs and other files directly within the Windows environment without requiring additional FTP software, you can set up a **Samba file server** on the Raspberry Pi. This allows shared folders to be accessed seamlessly from Windows.  

## Installation & Configuration  

1. **Install Samba:**  
   ```bash
   sudo apt update
   sudo apt install samba -y
   ```
2. **Create a shared directory (optional):**  
   ```bash
   mkdir -p /home/pi/shared
   chmod 777 /home/pi/shared
   ```
3. **Edit the Samba configuration file:**  
   ```bash
   sudo nano /etc/samba/smb.conf
   ```
   - Scroll to the bottom and add the following:
     ```
     [RaspberryPiShare]
     path = /home/pi/shared
     browseable = yes
     writeable = yes
     create mask = 0777
     directory mask = 0777
     public = yes
     ```
4. **Restart the Samba service:**  
   ```bash
   sudo systemctl restart smbd
   ```

5. **Find the Raspberry Pi's IP address (if needed):**  
   ```bash
   hostname -I
   ```

### Accessing the Shared Folder in Windows  

1. Open **File Explorer** on your Windows machine.  
2. In the address bar, type:  
   ```
   \\<RaspberryPi_IP>\RaspberryPiShare
   ```
   *(Replace `<RaspberryPi_IP>` with the actual IP address of the Raspberry Pi.)*  
3. Press **Enter** and you should now see the shared folder.  