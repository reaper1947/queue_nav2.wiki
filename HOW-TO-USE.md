Welcome to the queue_nav2 wiki!
# Queue Navigation using Nav2 (ROS2)

This repository demonstrates queue-based navigation using the ROS2 Navigation2 stack.

Instead of navigating to a single goal, the robot processes a queue of navigation goals sequentially.

The robot performs the following tasks:

1. Receive a list of goals
2. Send goals to Nav2
3. Navigate to each goal sequentially
4. Move to the next goal when the previous goal is reached

# Install 
```bash
git clone https://github.com/reaper1947/queue_nav2.git
```
Then build your pkg

Before running the queue node, Navigation2 must be running.

# Start Run
```bash
ros2 run queue_nav2 poi_manager 
```
# UI
```bash
python3 nav2_control_gui.py 
```

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/3bf03957-aebb-4e6c-a119-cbe3d1f23e0c" />

<img width="1900" height="700" alt="image" src="https://github.com/user-attachments/assets/a5ae2ab3-2df8-4e6d-a8b7-d04c269c90e3" />

This project is built on top of the ROS2 Navigation2 stack.
---
```bash
# System Architecture

Queue Goal Manager
        │
        ▼
Send Goal
        │
        ▼
Navigation2
        │
        ▼
Global Planner
        │
        ▼
Controller
        │
        ▼
cmd_vel
        │
        ▼
Robot Motion
```
---

# Repository Structure

queue_nav2
```bash
├── queue_nav2
│   ├── queue_node.py
│
├── launch
│   ├── queue_nav.launch.py
│
├── package.xml
├── setup.py
└── setup.cfg
```
