## Overview
In order to allow external ROS2 libraries/packages to know the state of each joint during simulation we developed an [O3DE Component](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/JointPublisherComponent.cpp) which stores the joint names of the robotic tree (coming from the URDF description) and the `HingeJointComponent`s in a map. 
It embodies the following ROS2 functionality:
* a **Publisher** of [JointState msg](https://docs.ros2.org/latest/api/sensor_msgs/msg/JointState.html) whose topic name is _< namespace >/joint_states_. (The namespace could be changed as explained in [Component activation: 1.](https://github.com/danielemorra98/o3de-extras/wiki/Joint-Publisher#component-activation).
> REMEMBER: the joints names are populated automatically into the "Joint Name" field of the `ROS2FrameComponent` when importing a URDF model. Otherwise, the user could always modify them assigning a custom string.

## Component activation

0. Load the robot model from the URDF importer. 
1. Add the `JointPublisherComponent` to the **base entity** of manipulator tree. Be aware that if the "Namespace Configuration" field of the `ROS2FrameComponent` is set as **Default**, it implies that the joint name will be populated as _<base_entity_name>/<joint_name>_. If you would like to keep only the _<joint_name>_ (for the compatibility with external ROS2 packages) set the field to be **Empty**.
2. Set the frequency of the ROS2 Publisher. If the simulation could not keep up with the frequency set, the publisher will execute every _Simulation Tick_.