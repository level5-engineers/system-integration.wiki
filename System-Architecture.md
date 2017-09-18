#### System Architecture

![System Architecture](https://raw.githubusercontent.com/level5-engineers/assets/master/images/SystemArchitecture.png)

Legend: the letters a-k indicate published ROS topics

- a: /camera/image_raw
- b: /current_pose
- c: /current_velocity
- d: /vehicle/dbw_enabled
- e: /traffic_waypoint
- f: /base_waypoints
- g: /final_waypoints
- h: /twist_cmd
- i: /vehicle/throttle_cmd
- j: /vehicle/brake_cmd
- k: /vehicle/steering_cmd

The diagram above illustrates the system architecture as specified by Udacity. The autonomous vehicle controller is composed of three major units: perception, planning, and control.

There are two modes in which the controller operates: 
- site: When at the test site, this mode is launched. It includes a camera_info topic. We may be able to emulate this mode with rosbags.
- styx: When using the term3 simulator, this mode is launched. The simulator communicates through server.py and bridge.py

These modes are started by roslaunch. For example, to run the styx (simulator) version we run:

`roslaunch launch/styx.launch`

In a way, the system is like the prior projects, except broken into modules which communicate through the ROS publisher/subscriber message model. If you are not already familiar with the overall architecture, I would suggest creating a branch on [github](https://github.com/level5-engineers/system-integration/wiki/Shared-Repository-Model), cloning the branch to your local machine, reading through the code, running it, investigating the logs produced, tweaking a few things [like adding a rospy.loginfo() statement in different nodes], and again examining the logs.

---

"Everything should be made as simple as possible but not simpler." -Einstein