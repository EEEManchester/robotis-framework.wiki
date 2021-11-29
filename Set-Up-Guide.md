# Set Up Guide
This page details the set up for using the actuators.

## Pre-requisite
1. Setserial 

## TL;DR
1. Configure the actuator's `baud rate` and `ID` in Windows using the Dynamixel Wizard.
2. Set the ROS driver `baud rate` and `ID` to be used in the `test_manager/config/test.robot` file.     
3. Enable [USB dialout](https://github.com/ROBOTIS-GIT/ROBOTIS-Framework/issues/62) and [timer thread]() permission as follows:

    ```
    sudo usermod -a -G dialout $USER
    sudo bash -c 'echo "@<user> - rtprio 99" > /etc/security/limits.d/user-rtprio.conf'
    (replace <user> with username)
    ```
    Relog (or restart) for the effects to take place.

4. Reduce USB latency as follows:

    ```
    setserial /dev/ttyUSB0 low_latency 
    ```
    Replace ttyUSB0 with your corresponding device e.g. ttyUSB1, ttyUSB2 etc.

5. Update the actuator parameters in `test_manager/config/dxl_init.yaml`. Some of the ROM and RAM registers can be set here.

## Actuator Parameters
The ROS driver scans for actuators on the serial bus (U2D2) at the specified `baudrate` and `ID` only, hence it is important to set these two parameters first in Windows using the Dynamixel Wizard. The remaining parameters (ROM and RAM registers) can be set from ROS. 

The ROS driver scans the actuators on the serial device (U2D2) selected based on the configuration specified by the user in `test_manager/config/test.robot`. The parameters for the actuators are specified in the `test_manager/config/dxl_init.yaml` file. These parameters are written to the actuators on initialization (this is the reason why the initial configuration of the actuators in Windows only focus on the baurate and ID).

The few parameters to take note of:
- control_cycle: Rate at which actuator current status is requested. This parameter is found in `test.robot`.
- Baudate: The rate at which the serial bus operates at. The higher it is the faster it is, but the shorter the distance of the daisy chain.
- ID: A unique number identification for each actuator.
- return_delay_time: The delay between the time which the actuator receives a request to the time it transmits data onto the bus. Generally set to zero for fast feedback but could cause collision on transmission bus. 
- operating_mode: Controller to be used e.g. position, velocity, torque, etc. 
- shutdown: Actuator shutdown when overload from voltage, current etc. A value of 20 enables only over-voltage. 

The `Bulk Read Items` in `test.robot` specifies the registers to be read from the actuators. The `Bulk Read` approach reads multiple registers of an actuator in a single shot. This approach requires that all the registers are located sequentially, e.g. 0x00 to 0x09. For registers that are not located sequentially, e.g. 0x00 and 0x10, these two registers should be added to the indirect registers, thus appearing sequential.


## USB latency
Reduce USB latency to achieve higher control rate. First check the USB latency timer with
``` bash
cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```

The default should be 16. Reduce it to 1ms as follows:
``` bash
echo 1 > /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```
In the above command the latency is reduced to 1ms. If the above does not work:
``` bash
setserial /dev/ttyUSB0 low_latency 
```
NB: The approach above requires that you repeat the command everytime the USB is unplugged. This can be addressed by introducing a udev rule that triggers the low_latency (more on this in udev rules section).


