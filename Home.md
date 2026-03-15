Welcome to the queue_nav2 wiki!
# Queue Navigation using Nav2 (ROS2)

This repository demonstrates queue-based navigation using the ROS2 Navigation2 stack.

Instead of navigating to a single goal, the robot processes a queue of navigation goals sequentially.

The robot performs the following tasks:

1. Receive a list of goals
2. Send goals to Nav2
3. Navigate to each goal sequentially
4. Move to the next goal when the previous goal is reached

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