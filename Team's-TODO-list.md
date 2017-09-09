#### Udacity suggests the following order

1. Waypoint Updater Node (Partial): Complete a partial waypoint updater which subscribes to /base_waypoints and /current_pose and publishes to /final_waypoints.
2. DBW Node: Once our waypoint updater is publishing /final_waypoints, the waypoint_follower node will start publishing messages to the/twist_cmd topic. At this point, we have everything needed to build the dbw_node. After completing this step, the car should drive in the simulator, ignoring the traffic lights.
3. Traffic Light Detection: This can be split into 2 parts:

- Detection: Detect the traffic light and its color from the /camera/image_raw. The topic /vehicle/traffic_lights contains the exact location and status of all traffic lights in simulator, so we can test our output.
- Waypoint publishing: Once we have correctly identified the traffic light and determined its position, we can convert it to a waypoint index and publish it.
4. Waypoint Updater (Full): We will use /traffic_waypoint to change the waypoint target velocities before publishing to /final_waypoints. Our car should stop at red traffic lights and continue moving when they are green. If the light is yellow, check distance to "stop line" and with current velocity determine if it makes sense to stop or continue through the intersection.

We need to break these major items into smaller tasks.

See also the repository [Projects tab](https://github.com/level5-engineers/system-integration/projects) and current issues and milestones.
