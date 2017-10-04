#### Optimization

As the vehicle moves along a path, the waypoint updater is responsible for making changes to the planned path. Presently, there are no dynamic obstacles other than the traffic lights. In theory, we can make a plan and then simply follow that plan, add to the end of that plan, and make adjustments when a traffic light changes state.

Currently, the code creates a completely new list of waypoints on each cycle. (This is inefficient...as an initial draft.)
This list contains the next 50 waypoints from our present position. The re-planning event occurs at a rate of once per pose callback (10 times per second). (In my own testing, I extended the list to 150 waypoints and moved the planning out of the pose callback to a timed loop, at a rate of once per second, or even once every three seconds. See the current `dev` branch. -James)

Ideally this planning can occur far less frequently.
For example only when a change in traffic light is detected or as we near the end of our current waypoint list.
Alternatively we might add a few new waypoints to the end of our current list (and avoid re-creating the entire list).

An optimized updater is important to the Drive-By-Wire node because it will reduce unnecessary accelerations due to plan changes. For instance, when the vehicle is approaching a red traffic light, a ramp down in velocity is planned. If the one plan is followed, the acceleration will be smoothly executed. On the other hand, presently the updater replans too frequently, and because the vehicle is in a new location, a new velocity ramp is created. This leads to interruptions in deceleration plan to the stop line.

Reminder: We should stop at the last waypoint in the global list. (Do not keep going around the track.)

https://carnd.slack.com/archives/C6NVDVAQ3/p1503519259000268

#### Waypoint Follower

There appears to be an implementation or usage issue in pure_pursuit_core.cpp. If the same plan is repeatedly presented to the waypoint follower, once the vehicle exceeds the lookahead distance (determined by velocity) from the beginning of the list, then rather than finding the next correct waypoint, the first point in the list is returned. In other words, if the same set of waypoints is given, then the node stops looking ahead and hangs on the zeroth item. It does not handle a plan with points too far in the past. As a result, we will need to trim the planned path of items already traversed and present a set of waypoints from the current vehicle position forward.