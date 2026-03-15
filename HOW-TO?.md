# How to Use Queue Navigation (queue_nav2)

This guide explains how to use the queue navigation system for controlling robot movement between multiple Points of Interest (POIs).

The system allows the robot to:

- Save the current robot position as a POI
- List all saved POIs
- Navigate to a single POI
- Navigate through multiple POIs sequentially (Queue)
- Navigate continuously in loop mode
- Pause, resume, or cancel navigation

---

# 1. Save Current Robot Pose

Save the robot's current position as a POI.

Open a terminal and run:

```bash
ros2 service call /save_current_pose std_srvs/srv/Trigger {}
```
# 2. List Saved POIs
To check all stored POIs:
```bash
ros2 service call /list_pois std_srvs/srv/Trigger {}
```
Example output:
```bash
std_srvs.srv.Trigger_Response(success=True, message="Available POIs: ['LM1', 'LM2', 'LM3']")
```
These names represent saved navigation locations.
# 3. Check POI Status
You can monitor navigation status using:
```bash
ros2 topic echo /poi_status
```
Example output:
```bash
[current_target: LM1 status: navigating](data: 'Moving: False | Target: None | Queue: [] | Loop: OFF')
```
This topic provides real-time navigation state.

# 4. Enable or Disable Loop Mode
Loop mode determines whether the robot continuously cycles through POIs.

Disable loop mode:
```bash
ros2 service call /set_loop_mode example_interfaces/srv/SetBool "{data: false}"
```
Enable loop mode:
```bash
ros2 service call /set_loop_mode example_interfaces/srv/SetBool "{data: true}"
```
# 5. Navigation Modes
Send the robot to one location.
---
# Mode 1: Navigate to a Single POI

Send the robot to one location.

Example:
```bash
ros2 service call /go_to_poi queue_nav2_interfaces/srv/GoToPoi "{poi_names: ['LM1'], loop_mode: false}"
```

Robot will:
Navigate to LM1
Stop after reaching the goal
---
# Mode 2: Queue Navigation (Multiple POIs)
Navigate through multiple POIs sequentially.

Example:
```bash
ros2 service call /go_to_poi queue_nav2_interfaces/srv/GoToPoi "{poi_names: ['LM1', 'LM3', 'LM2'], loop_mode: false}"
```
After reaching the last POI, navigation stops.
---
# Mode 3: Infinite Loop Navigation

Robot continuously loops through POIs.

Example:
```bash
ros2 service call /go_to_poi queue_nav2_interfaces/srv/GoToPoi "{poi_names: ['LM1', 'LM2'], loop_mode: true}"
```
Execution cycle:
```bash
LM1 → LM2 → LM1 → LM2 → ...
```
The robot will continue indefinitely until stopped.
---
# 6. Control Navigation
Pause robot movement.
```bash
ros2 service call /pause_nav std_srvs/srv/Trigger {}
```
The robot will stop temporarily but keep the navigation state.

Resume navigation after pause.
```bash
ros2 service call /resume_nav std_srvs/srv/Trigger {}
```
The robot will continue navigating to the remaining POIs.

Cancel the current navigation task.
```bash
ros2 service call /cancel_nav std_srvs/srv/Trigger {}
```
The robot will stop immediately and clear the current goal queue.

<html><head></head><body>
Service | Description
-- | --
/save_current_pose | Save robot pose as POI
/list_pois | Show stored POIs
/go_to_poi | Send robot to POI(s)
/pause_nav | Pause navigation
/resume_nav | Resume navigation
/cancel_nav | Cancel navigation
/set_loop_mode | Enable/disable loop

</body></html>

# Navigation Flow
Queue navigation follows this pipeline:
```bash
POI Queue
   │
   ▼
Queue Manager
   │
   ▼
Navigation2
   │
   ▼
Planner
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
