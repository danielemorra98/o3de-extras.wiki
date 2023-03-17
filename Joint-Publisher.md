## Overview
In order to allow external ROS2 libraries/packages to know the state of each joint during simulation we developed an [O3DE Component](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/JointPublisherComponent.cpp) which stores the joint names of the robotic tree (coming from the URDF description) and the `HingeJointComponent`s in a map. 
> REMEMBER: the joints names are populated automatically into the "Joint Name" field of the `ROS2FrameComponent` when importing a URDF model. Otherwise, the user could always modify them assigning a custom string.

## Component activation

Be aware that if the "Namespace Configuration" field of the `ROS2FrameComponent` is set as **Default**, it implies that the joint name will be populated as _<base_entity_name>/<joint_name>_. If you would like to keep only the _<joint_name>_ (for the compatibility with external ROS2 packages) set the field to be **Empty**