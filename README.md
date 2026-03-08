# Master-Thesis
My Master Thesis focused on the KUKA LBR Med, exploring teleoperation control and image segmentation with Deep Learning (DL).
The project was divided into two main phases:
1. Simulation Environment
The software stack for the simulation phase was:
- ROS: to develop the nodes and programs for managing the robotic teleoperation via the Haption 6D Desktop;
- Gazebo: to create the simulation environment for controlling the robot and testing its behavior;
- YOLOv11: to perform object detection and image segmentation.


2. Real Environment
For the physical environment, the stack was updated to:
- ROS2: all the codes were migrated from ROS 1 to ROS 2;
- KUKA LBR Med (follower) and Haption 6D Desktop (leader): respectively the robot manipulator and the haptic device used to perform teleoperation;

The system uses a position control strategy: the velocity commands are sent to the robot via dynamic control framework to manage the robot's movements.
