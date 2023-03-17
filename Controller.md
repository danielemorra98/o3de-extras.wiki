## Overview
This controller manages the execution of a trajectory (desribed as a set of points in joint space domain). It is developed as an [O3DE Component](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/ManipulatorControllerComponent.cpp) and embodies the following ROS2 functionality in order to communicate with MoveIt (the responsible ROS2 package for generating the trajectory):
* an [Action server](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/FollowJointTrajectoryActionServer.h) of [FollowJointTrajectory](http://docs.ros.org/en/noetic/api/control_msgs/html/action/FollowJointTrajectory.html) type is required in order to receive the trajectory coming from MoveIt. 

Every [trajectory point](http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectoryPoint.html) contains a `time_to_start` variable which indicates when the robotic arm should reach that point. These points become a target for the low level Controllers (current options is between PID or FeedForward).
At the start of the simulation or after the completion of a trajectory the controller keeps the robotic arm still at the last current position.

## Component activation
Follow these simple steps in order to use the robotic arm controller:

0. Load the robot model from the URDF importer. 
> REMEMBER: only Active Joints can be commanded on O3DE, so ensure that the "Use Motor" (under the "Motor Configuration" field) is set to on inside every `HingeJointComponent` of the tree (in O3DE if a joint establish the _parent_link_ -> _child_link_ connection, the corresponding `JointComponent` will be found attached to the child_entity).
1. Add the `JointPublisherComponent` to the entity at the base of manipulator tree.  Be aware that if the "Namespace Configuration" field of the `ROS2FrameComponent` is set as **Default**, it implies that the joint name will be populated as _<base_entity_name>/<joint_name>_. If you would like to keep only the _<joint_name>_ (for the compatibility with external ROS2 packages) set the field to be **Empty**
2. Add the `ManipulatorControllerComponent` to the entity at the base of manipulator tree.
3. **If** you choose PID as "Controller type" then you have to add a PID set of parameters for each manipulator's joint in "PIDs Configuration" field.

## Communication between ROS2
To figure out which joint to command with the target position value incoming from MoveIt, the component uses the map stored into the `JointPublisherComponent`. Having the same _joint_names_ between the afore mentioned map and the [trajectory message](http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) is the only requirement to have full compatibility between the simulation and the external MoveIt package. If you load a robotic arm in O3DE through URDF and use the same URDF as robot description for MoveIt, you won't have any issues.

### Test it
We imported a Panda robotic arm ([URDF description](https://github.com/danielemorra98/custom_panda_moveit/blob/master/urdf/panda.urdf)) to O3DE and run [this ROS2 package](https://github.com/danielemorra98/custom_panda_moveit) for obtaining the trajectory and evaluating the motion of the robot.

<img width="422" alt="Rviz_manipulator_demo" src="https://user-images.githubusercontent.com/48955695/225871147-db4c7f42-57b8-417b-8a61-c9de14d0e68e.png">

Through the Rviz panel you can specify the end-effector target pose you want by dragging the cyan sphere and rotating the knobs. When you are satisfied you can click on _Plan & Execute_ button and MoveIt will compute and send a trajectory through the FollowJointTrajectory server.