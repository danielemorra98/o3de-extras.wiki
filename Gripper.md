## Overview
The [Gripper Component](https://github.com/danielemorra98/o3de-extras/blob/manipulator_controller_component_pr/Gems/ROS2/Code/Source/Manipulation/GripperComponent.cpp) activates some physics features which mimic how a real gripper works. 
> Currently only supported for Vacuum gripper 

This component embodies the following ROS2 functionality:
* a **Server** of [Boolean](https://docs.ros2.org/latest/api/std_srvs/srv/SetBool.html) type which turns the gripper on/off.

### Vacuum simulated physics
The vacuum simulated effect is the resulting of the **RayCast** O3DE functionality. In a nutshell, a cone made up of multiple beams (with a length set in the _gripper_range_ field) spreads out from the Gripper entity (precisely **from its position** and along its **local x-axis**). If each of these beams collides with an object in its path, the distance _d_ between the beams source to the collision point is measured. According to that measure, three different physics behaviors are commanded:
1.  _d_ <= 5mm : the grasped object follows the same motion of the gripper, applying directly to it the gripper velocity. 
2.  5mm < _d_ <= gripper_range : the grasped object is affected by a force which is the result of the following math function:



## Component activation
Follow these simple steps in order to use the robotic arm controller:

0. Load the robot model from the URDF importer. 

1. Add the `GripperComponent` to the entity which would behave as a gripper. Set the following parameters (currently referring only to the vacuum gripper):

   1. "Gripper range": max distance beyond which the gripper is not effective.
   2. "Gripper Cone angle": the cone opening angle responsible for the suction effect.
   3. "Max Gripper Force": the maximum force the gripper can exert on an object (the  resultant of all beams).
   4. "Ignore Layer Collision": set the integer value which refers to collision layer to be ignored by the gripper's beams
   5. "Visualization toggle": set to ON if you want the beams to be shown.

2. Set the entities which the gripper has not to be effective to:
   1. Add a Collision Layer inside the PhysX Configuration panel.
   2. Assign this layer to each entity representing the object you do not want the gripper to react with. This can be done inside the Collision Component panel of the specific entity.
   > Remember that if the Gripper entity owns a Collision Component, you need to add it to the Ignoring Collision Layer (the gripper should not "see" itself)


## Communication through ROS2
To figure out which joint to command with the target position value incoming from MoveIt, the component uses the map stored into the `JointPublisherComponent`. Having the same _joint_names_ between the afore mentioned map and the [trajectory message](http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) is the only requirement to have full compatibility between the simulation and the external MoveIt package. If you load a robotic arm in O3DE through URDF and use the same URDF as robot description for MoveIt, you won't have any issues.

## Test
### O3DE 
An entity simply depicted as a Box was added as a child of the End-Effector entity of a Delta Robot. 

<img width="422" alt="Rviz_manipulator_demo" src="https://user-images.githubusercontent.com/48955695/225871147-db4c7f42-57b8-417b-8a61-c9de14d0e68e.png">

Through the Rviz panel you can specify the end-effector target pose you want by dragging the cyan sphere and rotating the knobs. When you are satisfied you can click on _Plan & Execute_ button and MoveIt will compute and send a trajectory through the FollowJointTrajectory server.