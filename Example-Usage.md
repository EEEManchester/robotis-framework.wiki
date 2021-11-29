Example terminal line commands to move joints.
 
## Goal Position
Set a joint to 0.2 rad.
```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_position'
joint_name:
- 'joint_1'
data_length: 4
value:
- 0.2" 
```

Set multiple joints to its respective desired position.
```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_position'
joint_name:
- 'wheel_2'
- 'wheel_1'
data_length: 4
value:
- 0.2
- 1.1" 
```

## Goal Velocity
Set the velocity to 1.2 rad/s
```
rostopic pub -1 /robotis/sync_write_multi_float  robotis_controller_msgs/SyncWriteMultiFloat "item_name: 'goal_velocity'
joint_name:
- 'wheel_3'
data_length: 4
value:
- 1.2"
```

## Toggle Torque
Toggle torque for joints:
```
rostopic pub -1 /robotis/sync_write_item  robotis_controller_msgs/SyncWriteItem "item_name: 'torque_enable'
joint_name:
- 'wheel_1'
- 'wheel_2'
value:
- 1
- 1 " 
```