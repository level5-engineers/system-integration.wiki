#### Optimization

As the vehicle moves along a path, the waypoint updater is responsible for making changes to the planned path. As we move along the path, presently there are no dynamic obstacles other than the traffic lights. In theory, we can make a plan and then simply follow that plan.

Currently, the code creates a completely new list of waypoints on each cycle. This is inefficient.
This list contains the next 150 waypoints from our present position.
The re-planning event occurs at a rate of one per second.

Ideally this planning can occur far less frequently.
For example only when a change in traffic light is detected or as we near the end of our current waypoint list.
Alternatively we might add a few new waypoints to the end of our current list (and avoid re-creating the entire list).