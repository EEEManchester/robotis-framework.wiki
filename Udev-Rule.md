Give a symbolic link to U2D2 to remove the need of having to plug in devices at the _right_ sequence (even at the _right_ sequence, it may not appear with the correct numbered sequence e.g. ttyUSB1).

The udev rules is located in `misc/99-u2d2.rules`. For a new PC and U2D2, update the parameters and add this file to `/etc/udev/rules.d`,
```
sudo cp 99-u2d2.rules /etc/udev/rules.d/
```

## Modify Udev Rules
Hardware connected via USB ports can have udev rules associated with them to retain the naming. The addition or replacement of these hardware thus necessitates the udev rules to be updated accordingly. The steps below detail the procedure to follow:

In terminal, run
```
udevadm monitor -u
```
Unplug and plug the new hardware device. The terminal should show a list:
```
UDEV  [3222.754303] add      /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/ttyUSB0 (usb-serial)
UDEV  [3222.754417] add      /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/gpiochip0 (gpio)
UDEV  [3222.760923] add      /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/ttyUSB0/tty/ttyUSB0 (tty)
```

Take note of the first item `/devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/ttyUSB0`. Enter in the terminal
```
udevadm info -ap /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/ttyUSB0
```
Search for the listing that provides unique identifiers to the hardware device, in particular `ATTRS{idVendor}`, `ATTRS{idProduct}`, and `ATTRS{serial}`.  

An example for a udev entry:
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6014", ATTRS{serial}=="FT3M9YHH", SYMLINK+="dynamixel"
```
This entry can then be added to `/etc/udev/rules.d/99-usb-serial.rules`. New rules added will take place after a system restart or execute in terminal
```
sudo udevadm control --reload-rules && udevadm trigger
``` 

If symlink works, running
```
ls -l /dev/my_symlink_name
```
should output, for example if the symlink is linked to ttyUSB1
```
xxxxx Date /dev/my_symlink_name -> ttyUSB1
```
