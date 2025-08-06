# ROS2 Turtlesim Task 🐢

##  Project Description
This project is part of an Artificial Intelligence and Robotics training program using ROS2.  
We used the turtlesim package to control a virtual turtle, explore fundamental ROS2 concepts such as Nodes and Topics, and execute basic CLI commands to interact with the system.

---

##  Key Concepts

##  What is a Node?
A Node in ROS2 is a small program that performs a specific task.  
In this project, we used:
- /turtlesim: Responsible for drawing and moving the turtle.
- /teleop_turtle: Receives keyboard input to control the turtle.

---

##  What is a Topic?
A Topic is a communication channel where nodes can send (publish) or receive (subscribe to) data.  
It's how nodes in ROS2 communicate with each other.

---

##  Topics Observed in This Project

| Topic Name | Description |
|------------|-------------|
| /turtle1/cmd_vel | Used to publish velocity commands to move the turtle |
| /turtle1/pose | Publishes the turtle’s current position and orientation |
| /turtle1/color_sensor | Detects the color under the turtle |
| /parameter_events | Tracks changes in parameters (not used here) |
| /rosout | Displays log messages from ROS nodes |

---

##  Tools & Resources Used

| Tool | Link |
|------|------|
| VirtualBox | [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads) |
| Ubuntu MATE 22.04 ISO | [https://cdimages.ubuntu.com/ubuntu-mate/releases/22.04/release/](https://cdimages.ubuntu.com/ubuntu-mate/releases/22.04/release/) |
| ROS2 Humble Installation | [https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) |
| Turtlesim Tutorial | [https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim.html](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Introducing-Turtlesim.html) |

---

##  ROS2 Commands Executed

ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
ros2 node list
ros2 topic list
