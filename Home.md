# Robotis Framework 
[Robotis Framework e-manual](http://emanual.robotis.com/docs/en/software/robotis_framework_packages/)

> This package is responsible for following functions.

>    Initialization <br>
>        Load robot information file(.robot) and initialize the robot with the [[robotis_device]] package. <br>
>        Configures initial value for each joint by loading initialization file(.yaml). <br>
>        Gets ready to use sync write and bulk read for the joint control. <br>
>    Periodically call process() function by the timer (default cycle: 8 msec) <br>
>        The startTimer() creates a thread that calls process() function periodically. <br>
>    What process() does : <br>
>        Receives status packets with Bulk Read to get status of each sensors and joints. <br>
>        Transfers the result value of the Motion Module with Sync Write. <br>
>        Transfers instruction packet to each sensors and joints with Bulk Read. <br>
>        Calls process() function of the Sensor Module in the list and saves the result value. <br>
>        Calls process() function of the Motion Module in the list and saves the result value. <br>
>        Publishes current value and target value in the form of ROS Topic. <br>


Note that we are using a modified version of this package, there will be some differences to the e-manual

## To add root permissions to U2D2 
[github issue](https://github.com/ROBOTIS-GIT/ROBOTIS-Framework/issues/62)

``` bash
sudo usermod -a -G dialout $USER
sudo bash -c 'echo "@user - rtprio 99" > /etc/security/limits.d/user-rtprio.conf'
(replace user with username)

```
## To reduce USB latency
``` bash
echo 1 > /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```
in this case the latency is reduced to 1ms. Check latency timer with
``` bash
cat /sys/bus/usb-serial/devices/ttyUSB0/latency_timer
```

## To check the ID of a single dynamixel:

``` bash
roslaunch dynamixel_workbench_single_manager single_manager.launch
```

## Files of importance: 

Config:

``` bash
roscd test_manager/
joint_manager/config/mirrax.robot
joint_manager/config/dxl_init.yaml 

robotis-framework/robotis_device/devices/XM-430-W350.device

```

### Example config 

mirrax.robot

```bash 
[ control info ]
control_cycle = 2   # milliseconds

[ port info ]
# PORT NAME  | BAUDRATE | DEFAULT JOINT
/dev/ttyUSB0 | 115200  | wheel_3


[ device info ]
# TYPE    | PORT NAME    | ID  | MODEL    | PROTOCOL | DEV NAME         | BULK READ ITEMS
dynamixel | /dev/ttyUSB0 | 3  | XM-430-W350  | 2.0      | wheel_3      	| present_position, present_velocity, present_current
```

dxl_init.yaml

```xml
wheel_3 :   # XM-430-W350
   return_delay_time     : 0    # item name : value
   operating_mode        : 1    # 0: current; 1: velocity; 3: position; 5: current base position; 20: pwm
   shutdown              : 20
   homing_offset         : 0
   max_position_limit    : 4000
   min_position_limit    : 1
   velocity_limit        : 150
   goal_position         : 2048   # 0-4095
   goal_current          : 1941   # 0-1941
   goal_velocity         : 50    # 0-1023
   position_p_gain       : 850    # 0-16383
   position_i_gain       : 0      # 0-16383
   position_d_gain       : 0      # 0-16383
   velocity_p_gain       : 50
   velocity_i_gain       : 0
   profile_velocity      : 40
   profile_acceleration  : 0
```

```bash 

https://github.com/arduino/Arduino/wiki/Unofficial-list-of-3rd-party-boards-support-urls

```

```bash 
cd ~/catkin_MIRRAX/ && gedit src/mirrax125/src/kinematics.cpp && catkin_make && roslaunch mirrax125 robot_visual_test.launch
```

offset.yaml

```xml
offset:
  wheel3: 0
init_pose_for_offset_tuner:
  wheel3: 0
```


Launch:

```bash 
roslaunch joint_manager joint_manager.launch 
```


## Message types



## goal_position
```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_position'
joint_name:
- 'wheel_2'
- 'wheel_1'
data_length: 4
value:
- 0
- 1" 
```

```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_position'
joint_name:
- 'wheel_1'
- 'wheel_2'
data_length: 4
value:
- 2
- -2"
```

```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_velocity'
joint_name:
- 'wheel_3'
data_length: 4
value:
- 10"
```

```
rostopic pub -1 /robotis/sync_write_item  robotis_controller_msgs/SyncWriteItem "item_name: 'torque_enable'
joint_name:
- 'wheel_1'
- 'wheel_2'
value:
- 1
- 1 " 
```

###


```cd ~/catkin_MIRRAX/ && gedit src/mirrax125/src/kinematics.cpp && catkin_make && roslaunch mirrax125 robot_visual_test.launch```
