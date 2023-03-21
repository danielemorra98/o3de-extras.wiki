## Overview
This controller commands the three motors of a Delta Robot. It embodies the following ROS2 functionality:

* a **Subscriber** of [JointState msg](https://docs.ros2.org/latest/api/sensor_msgs/msg/JointState.html) type whose topic name is _< namespace >/desired_joint_state_ (The namespace could be changed as explained in [Component activation: 1.](https://github.com/danielemorra98/o3de-extras/wiki/Joint-Publisher#component-activation).

Whenever the subscriber listens to a new message, the controller sets the target position derived from the msg for each of the three motors. From this point on, PID controllers compute the commands and every _Simulation Tick_ they are sent to the joints.

## Component activation
Follow these simple steps in order to use the robotic arm controller:

0. Load the robot model from the URDF importer or import the corresponding Prefab. 
> REMEMBER: only Active Joints can be commanded on O3DE, so ensure that the "Use Motor" (under the "Motor Configuration" field) is set to on inside every `HingeJointComponent` of the tree (in O3DE if a joint establish the _parent_link_ -> _child_link_ connection, the corresponding `JointComponent` will be found attached to the child_entity).
1. Add the `JointPublisherComponent` to the entity at the base of manipulator tree and follow the [instructions](https://github.com/danielemorra98/o3de-extras/wiki/Joint-Publisher#component-activation) for its setup.
2. Add the `DeltaRobotControllerComponent` to the entity at the base of manipulator tree.
3. In the "Motor Configuration" field, specify the three entities which contain the motorized hinge joints and set the parameters of the PID for each of them

## Communication between ROS2
To figure out which joint to command with the target position value incoming from MoveIt, the component uses the map stored into the `JointPublisherComponent`. Having the same _joint_names_ between the afore mentioned map and the [trajectory message] (http://docs.ros.org/en/melodic/api/trajectory_msgs/html/msg/JointTrajectory.html) is the only requirement to have full compatibility between the simulation and the external ROS2 package.

## Test
### O3DE
A Delta Robot model was imported from a URDF file. The kinematic tree had to be closen "manually" since URDF format does not allow for closed kinematics description. In order to do that the remaining required joints were added to the model. 

### ROS2 External package
To send the joint target positions to the controller, the inverse kinematic needs to be performed. In other words, starting from a desired position of the end effector, the configuration of the robot is computed, resulting in the angles of the three motorized hinge joints. Afterwards, these are sent to the simulation. Look at [this ROS2 package](https://github.com/danielemorra98/delta_robot_ROS2) for more details.