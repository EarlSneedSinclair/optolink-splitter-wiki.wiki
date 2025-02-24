### Connecting 1-Wire Sensors to a Raspberry Pi  

This section describes how to connect and configure 1-Wire sensors, such as the **DS18B20 temperature sensor**, to a Raspberry Pi. The example below shows a typical wiring setup using a **DS18B20 sensor and a Raspberry Pi**.  

![Raspberry Pi with DS18B20](https://github.com/user-attachments/assets/a03c4f3f-2e95-47cc-9cd6-10740779e4e1)  
[Image Source: https://www.kompf.de/weather/pionewiremini.html](https://www.kompf.de/weather/pionewiremini.html)  

### Hardware Setup  

The DS18B20 sensor uses the **1-Wire protocol**, requiring only a single data line for communication. The standard wiring includes:  

- **VCC (3.3V or 5V)** – Power supply for the sensor  
- **DATA (GPIO4 by default)** – Communication line for 1-Wire signals  
- **GND (Ground)** – Common ground connection  

A **4.7kΩ pull-up resistor** should be placed between **VCC and DATA** to ensure stable communication.  

#### Alternative Wiring Option  
The DS18B20 can also be wired with just **1-Wire + GND** instead of the full 3-wire setup.  
More details are available here: [https://www.kompf.de/weather/pionewiremini.html](https://www.kompf.de/weather/pionewiremini.html).  

### System Configuration  

1. **Enable 1-Wire in the Raspberry Pi Configuration**  
   Add the following line to `/boot/config.txt`:  
   ```ini
   dtoverlay=w1-gpio,gpiopin=4
   ```

2. **Reboot the System**  
   After modifying the configuration file, reboot the Raspberry Pi.  

3. **Modify the Settings File**  
   - Open the `settings.ini` file.  
   - Uncomment the 1-Wire settings (**both sections**).  
   - Adjust the serial number(s) of the connected sensors accordingly.  

   The serial numbers of detected sensors can be found in:  
   ```bash
   /sys/bus/w1/devices/
   ```

   **Assigning Addresses:**  
   - Addresses can be freely chosen for sensor identification in the polling mechanism.  
   - **Avoid using Optolink addresses that are already assigned to polling items.**  
   - Addresses **>FFFF** can be used since the address is an integer, and 1-Wire does not rely on the VS2 protocol.  

### ⚠ Important Notes  
- Reading 1-Wire sensors takes significantly longer than reading an Optolink data point.  
