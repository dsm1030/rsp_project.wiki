# tb_follower_srvcli
tb_follower_srvcli is an actionlib server & client implementation.

# Nodes
## 1. server_node

This node includes the core following algorithm for the turtlebot. Taking both artag and laserscan information, it will publish the command velocities for the robot.

### 1.1  Subscribed Topics

- tag_filtered (tb_follower_msgs/ar_tag) \
ar tag's relative position in polar coordinates
- scan_filtered (sensor_mesgs/LaserScan) \
filtered laserscan information

### 1.2 Published Topics

- cmd_vel (geometry_msgs/Twist) \
command velocity for turtlebot

### 1.3 Parameters

- status (boolean, default: 0) \
this parameter will start/stop the actionlib goal: follow. Control of this parameter is enabled in the client gui.

- follow_range (double, default: 0.5) \
this parameter adjust the following distance between the follower and followee. Control of this parameter is enabled in the client gui.
