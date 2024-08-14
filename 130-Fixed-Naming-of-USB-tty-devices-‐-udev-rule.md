see what you have:

`ls -la /dev/serial/by-id/`

![grafik](https://github.com/user-attachments/assets/c6a1ba31-2e07-4c4f-b94e-1f74dfa08bd4)

identify 'ID' of the device by

`lsusb`

![grafik](https://github.com/user-attachments/assets/219af6c2-a412-441a-b986-c709c319f1ea)

get detailed info of the device by

`lsusb -v -d <'ID'>`

![grafik](https://github.com/user-attachments/assets/b80d5a6c-3a8c-4da1-82fd-f27cff265f60)

usually the best thing would be to use the serial number for identification, in case of that funny adapter the serial is '0', so in this case we have to use the combination of vendor and product and hope that we don't will have a second device of this...

to apply a user defined name to that device, create an new udef rule:

`sudo nano /etc/udev/rules.d/99-usb-serial.rules`

copy & paste this (for each tty device you like to apply a name defined by you):

```
# we don't have unique serial here
#SUBSYSTEM=="tty", ATTRS{iSerial}=="12345678", SYMLINK+="ttyMyPort"
# so we use vendor and product
SUBSYSTEM=="tty", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="2303", SYMLINK+="ttyMyPort"
```

for serial, sometimes ATTRS{serial} works, sometimes ATTRS{iSerial} works, sometimes ATTR{serial} - you need have a look at how it is given and to give it a try...

save that file! afterwards you need to reload the udev rules

`sudo udevadm control --reload-rules && sudo udevadm trigger`

now you should see your applied name using
 
`ls /dev/tty*` (or whatever name you have choosen)

![grafik](https://github.com/user-attachments/assets/cfc6b526-7982-46cc-94ee-1e751ff198e6)
(in my case I used 'ttyVito' for the Optolink)

Now you can specify the port by using "/dev/ttyMyPort" eg. in the settings_ini  


