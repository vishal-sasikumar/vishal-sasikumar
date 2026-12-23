# VISHAL SASIKUMAR

**MS Robotics & Autonomous Systems (AI Track) · Arizona State University · May 2027**

I build robot simulation pipelines and intelligent manipulation systems at the intersection of ROS2, deep learning, and real-time control. Currently seeking 2027 internships and New Grad roles in robot simulation, digital twins and autonomous systems.

## Tech Stack

| Domain | Tools |
|---|---|
| Robot Simulation | ROS2 · Gazebo · DQ Robotics · MATLAB · URDF |
| Mobile Robotics | Nav2 · Cartographer SLAM · AMCL · robot_localization (EKF) · TurtleBot3 |
| Multi-Robot Systems | Robotarium · Formation Control · Consensus · Control Barrier Certificates |
| Manipulation & Control | MoveIt 2 · ros2_control · Dobot Magician Lite · Denso VS050 · Pick & Place · QP Control |
| AI & Perception | YOLOv8 · OpenCV · PyTorch · TensorFlow · CNNs · GANs |
| LLM & Agents | Gemini 2.5 Flash · Tool-augmented LLM · Agentic AI |
| Planning | PDDL · STRIPS · Fast Downward · A* · Minimax |
| Languages & Tools | Python · C++17 · MATLAB · JavaScript · HTML/CSS · Linux (Ubuntu) · Git · Docker · pytest · GoogleTest · GitHub Actions CI · TCP sockets |

## Featured Projects

**🦾 [ROS 2 Manipulation Cell](https://github.com/vishal-sasikumar/ros2-manipulation-cell) — Simulated Pick-and-Place Work Cell**<br>
A Panda arm in Gazebo picks parts and places them where a job list says. MoveIt 2 plans the motions, a C++ lifecycle node runs each pick and place as a ROS 2 action with grasp checks, a Python task manager retries only while the gripper is empty, and an operator runs the cell from a web panel. 50/50 benchmark cycles in simulation (mean 8.3 s), 72 tests and a Docker image in CI. `ROS2` `MoveIt2` `Gazebo` `C++` `Python` `Docker`<br>
<img src="https://raw.githubusercontent.com/vishal-sasikumar/ros2-manipulation-cell/main/docs/cell_demo.gif" alt="The simulated arm moves a green part while the web panel shows its live status" width="480">

**🏭 [Autonomous Warehouse Robot](https://github.com/vishal-sasikumar/warehouse-robot-sim) — SLAM, Sensor Fusion & Navigation**<br>
TurtleBot3 maps a 14×10 m Gazebo warehouse with Cartographer SLAM, localizes with AMCL, and autonomously visits shelf locations with Nav2 (5/5 goals). EKF fusion of wheel odometry + IMU cut heading drift from 21° → ~0°. `ROS2` `Gazebo` `Nav2` `SLAM` `EKF` `Python`

**⚙️ [Equipment Controller Simulator](https://github.com/vishal-sasikumar/equipment-controller-sim) — Multithreaded Controller for a Simulated Robot**<br>
Multithreaded Python controller for a simulated 3-axis robot, with a TCP interface, fault injection and automatic recovery. Includes a C++17 version of the driver and state machine. 153 Python and 13 C++ tests run in CI on Linux and Windows. `Python` `C++17` `TCP` `pytest` `GoogleTest` `CMake` `GitHub Actions`<br>
<img src="https://raw.githubusercontent.com/vishal-sasikumar/equipment-controller-sim/main/docs/robot.gif" alt="Animation of the simulated 3-axis robot moving under the controller" width="480">

**🤝 [Squeeze-Through Explorer](https://github.com/vishal-sasikumar/Squeeze-through-explorer) — Multi-Robot Formation Control**<br>
Team project with Harish Anand (ASU MAE 598). A 5-robot team switches between a spread formation and a single-file line using a noisy width measurement and a hysteresis rule. 0 wall violations vs 515 for a fixed spread formation in the Robotarium simulator. `Python` `Robotarium` `NumPy` `SciPy`

**🤖 [Denso VS050 — Dual Quaternion Kinematics](https://github.com/vishal-sasikumar/denso-vs050-digital-twin)**<br>
6-DOF robot simulation using DQ Robotics: dual quaternion FK, constrained QP motion control with plane and sphere constraints, workspace analysis. `MATLAB` `DQ Robotics` `digital-twin`

**🧠 [LLM-Driven Robot Manipulation](https://github.com/vishal-sasikumar/llm-robot-manipulation)**<br>
Gemini 2.5 Flash controls a Dobot arm through 16 specialized tools, with RANSAC affine calibration and HSV object detection. `Python` `Gemini` `OpenCV` `agentic-AI`

**👁️ [YOLO Object Detection + Palletizing](https://github.com/vishal-sasikumar/dobot-yolo-palletizing)**<br>
A pretrained YOLOv8 model classifies food vs vehicle in real time, and a Dobot sorts the objects into pallets autonomously. `Python` `YOLOv8` `OpenCV`

**🗺️ [Robot Task Planning with PDDL](https://github.com/vishal-sasikumar/ai-robot-planning-pddl)**<br>
PDDL task planning with the Fast Downward planner for BookWorld and CafeWorld robot domains. `PDDL` `STRIPS` `Python`

**📐 [FK/IK + Workspace Analysis](https://github.com/vishal-sasikumar/dobot-kinematics-matlab)**<br>
Geometric forward/inverse kinematics for Dobot Magician Lite, URDF simulation, spherical workspace sweep. `MATLAB` `Robotics Toolbox` `URDF`

**📦 [Pick & Place Automation](https://github.com/vishal-sasikumar/dobot-pick-and-place)**<br>
Suction cup + gripper pick-and-place with full forward/reverse pass. `Python` `pydobot`

**🎮 [Autonomous Tic-Tac-Toe Robot](https://github.com/vishal-sasikumar/dobot-tictactoe-minimax)**<br>
Minimax AI computes optimal moves, and the Dobot physically draws symbols on paper. `Python` `Minimax` `computer-vision`

## Education

- **MS Robotics & Autonomous Systems (AI Track)** · Arizona State University · 2025–2027
- **BTech Computer Science** · SRM Institute of Science and Technology · 2021–2025 · CGPA 8.51

## Certifications

- 🏆 Universal Robots Academy — e-Series Core, e-Series Application, CB3, Risk Assessment (Oct 2025)
- 🏆 MathWorks — Deep Learning in MATLAB, ML Techniques, Advanced MATLAB Programming (Sep 2025)
- 🏆 IBM Python for Data Science · Cisco Python Essentials 1 · Simplilearn Intro to AI

## Publication

📄 ICSEIT 2K25 International Conference — "Innovative Campus Solutions: Building a Smart Education Application" | Apr 2025 | ISBN: 978-93-342-0319-6

## Connect

[LinkedIn](https://linkedin.com/in/vishalsasikumar) · [Email](mailto:vishal772574@gmail.com) · [Portfolio](https://vishal-sasikumar.vercel.app)

📍 Tempe, AZ · Open to 2027 internships & New Grad roles · F-1 · CPT/OPT eligible

