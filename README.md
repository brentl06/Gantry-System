# Gantry-Code-Private
Host of the in-progress ROS2-based data collection system for the 3-axis gantry system. 
<img width="657" height="628" alt="Screenshot 2026-12-08 at 3 24 56 PM" src="https://github.com/user-attachments/assets/2770d780-d91e-41c3-a286-099023fb604c" />

## 09/25/2026 Update:
- Previous torque issue was resolved. The controller never requested the current values from the Pi, so tweaks to the robot_state were made
- CAN issues came up as the controller loop was previously running at 2.7-8Hz, resulting in large stepping commands in the motor (jolting). Resolved by having the socket CAN interface not wait for the the queued frames to appear
