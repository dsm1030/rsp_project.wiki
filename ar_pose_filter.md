# ar_pose_filter

# Nodes
## 1. ar_filter_node

ar_filter_node will convert the normal AR tag's 3d pose information into a 2d polar coordinate centered at the robot's base. It also detects if the AR tag is constantly being picked up.

### 1.1  Subscribed Topics

- ar_pose (geometry_msgs/PoseStamped) \
ar tag's pose provided by the recognition package (aruco_ros)

### 1.2 Published Topics

- tag_filtered (tb_follower_msgs/ar_tag) \
ar tag's relative position in polar coordinates
