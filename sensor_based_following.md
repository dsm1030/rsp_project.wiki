# sensor_based_following
This is an simple implementation of following algorithms using only laserscan. The turtlebot will follow the closest objected detected by the laserscan.

***

# Nodes
## 1. follower_node

This node includes the core following algorithm for the turtlebot. 

### 1.1  Subscribed Topics

- scan_filtered (sensor_mesgs/LaserScan) \
filtered laserscan information

### 1.2 Published Topics

- cmd_vel (geometry_msgs/Twist) \
command velocity for turtlebot