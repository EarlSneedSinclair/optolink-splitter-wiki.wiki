# Fixed Naming of USB tty Devices – Udev Rule  

By default, USB serial devices (e.g., adapters) get assigned different `ttyUSBX` names on each boot, which can cause issues when referencing them in configurations.  
To ensure a **fixed device name**, you can use a **udev rule**.  

---

## Identify the Device  

### 1️⃣ Check Existing USB Serial Devices  
Run the following command to see your connected USB serial devices:  
```bash
ls -la /dev/serial/by-id/
```
![Device List](https://github.com/user-attachments/assets/c6a1ba31-2e07-4c4f-b94e-1f74dfa08bd4)

---

### 2️⃣ Identify the Device ID  
List all connected USB devices:  
```bash
lsusb
```
![USB List](https://github.com/user-attachments/assets/219af6c2-a412-441a-b986-c709c319f1ea)

Find the **ID** of the device in the format `Vendor:Product`.  

---

### 3️⃣ Get Detailed Device Information  
Use the following command to get full details:  
```bash
lsusb -v -d <'ID'>
```
*(Replace `<ID>` with the actual Vendor:Product ID.)*  
![Detailed USB Info](https://github.com/user-attachments/assets/b80d5a6c-3a8c-4da1-82fd-f27cff265f60)

---

## Creating a Udev Rule for Fixed Naming  

The **best practice** is to use the **serial number** of the device for identification.  
However, some adapters have a serial of `'0'`, making it unreliable. In such cases, you can use a combination of **vendor and product ID** instead.

### 1️⃣ Create a New Udev Rule  

```bash
sudo nano /etc/udev/rules.d/99-usb-serial.rules
```

Copy & paste the following rule (for each `tty` device you want to define a fixed name for):  

```
# If the device has a unique serial number, use this method:
# SUBSYSTEM=="tty", ATTRS{iSerial}=="12345678", SYMLINK+="ttyMyPort"

# If the device does not have a valid serial, use vendor & product ID:
SUBSYSTEM=="tty", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="2303", SYMLINK+="ttyMyPort"
```

> ⚠ **Note:**  
> - For some devices, **ATTRS{serial}**, **ATTRS{iSerial}**, or **ATTR{serial}** may work instead.  
> - Check the output of `lsusb -v -d <ID>` to determine which attribute is available.

---

### 2️⃣ Apply the New Rule  

After saving the file, reload the **udev rules** with:  
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

---

### 3️⃣ Verify the Fixed Name  

Run the following command to check if your custom name appears:  
```bash
ls /dev/tty*
```
*(Replace `ttyMyPort` with the name you defined in the udev rule.)*  

![Custom Named Device](https://github.com/user-attachments/assets/cfc6b526-7982-46cc-94ee-1e751ff198e6)  
*(In this example, the Optolink adapter is named `ttyVito`.)*

---

## Using the Fixed Port Name  

Now you can reference the device using the **fixed name**, e.g., in `settings.ini`:  
```
/dev/ttyMyPort
```

This ensures that your device is always assigned the correct port name, preventing issues on reboot.

---

✅ **Your fixed USB device name is now set!** 🎉  
Let me know if you need further refinements! 🚀😊
