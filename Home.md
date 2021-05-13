# Welcome to the rsp_project wiki !

rsp_project is a ROS implementation that enables Turtlebot3 to detect and follow objects, utilizing ar tag detection

Here is a detailed documentation of the implementation

## Tutorial

Tutorial can be found in README.md or [here](https://github.com/dsm1030/rsp_project/wiki/tutorial)

## Package List

1. laserscan_filter \
  config and launch laser_filter node to filter laser scan info
2. aruco_marker_finder \
  utilizes aruco_ros to pick up ar tag pose
3. [ar_pose_filter](https://github.com/dsm1030/rsp_project/wiki/ar_pose_filter) \
  a sub/pub node that transforms tag pose into polar coordinate and keeps publishing the newest info
4. [sensor_based_following](https://github.com/dsm1030/rsp_project/wiki/sensor_based_following) \
  a sub/pub node that performs laser-only following
5. [tb_follower_msgs](https://github.com/dsm1030/rsp_project/wiki/tb_follower_msgs) \
  all the custom messages
6. [tb_follower_actions](https://github.com/dsm1030/rsp_project/wiki/tb_follower_actions) \
  follow action 
7. [tb_follower_srvcli](https://github.com/dsm1030/rsp_project/wiki/tb_follower_srvcli)
   - server_node: actionlib server: follow object from both artag&laserscan info, maps target position to own velocity cmd.
   - client_node: actionlib client & rqt server: send/cancel goal from rqt, adjust following distance
8. tb_follower_launch \
  a launch pkg


