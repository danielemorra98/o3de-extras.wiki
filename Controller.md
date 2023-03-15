## Overview
The controller is developed as an [https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/ManipulatorControllerComponent.cpp](O3DE Component). It embodies the following ROS2 functionality in order to communicate with MoveIt (the responsible ROS2 package for generating the compliant trajectory):
* an [Action server](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/FollowJointTrajectoryActionServer.h) of [FollowJointTrajectory](http://docs.ros.org/en/noetic/api/control_msgs/html/action/FollowJointTrajectory.html) type is required in order to receive the trajectory coming from MoveIt which is a cluster of target positions for each joint. 

Every [trajectory point](http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectoryPoint.html) contains a `time_to_start` variable which indicates when the robotic arm should reach that point. These points become a target for the low level Controllers (current options is between PID or FeedForward).
At the start of the simulation or after the completion of a trajectory the controller keeps the robotic arm still at the last current position.

## Component activation


## Communication between ROS2
To figure out which joint to command with the target position value incoming from MoveIt, the component uses the map stored into the `JointPublisherComponent`. Having the same _joint_names_ between the afore mentioned map and the [trajectory message](http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) is the only requirement to have full compatibility between the simulation and the external MoveIt package. If you load a robotic arm in O3DE through URDF and use the same URDF as robot description for MoveIt, you won't have any issues.