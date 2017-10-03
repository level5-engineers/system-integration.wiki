#### Pure Pursuit Algorithm

http://ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf

#### Quaternions

https://web.archive.org/web/20120417090529/http://www.itu.dk/people/erikdam/DOWNLOAD/98-5.pdf

http://quaternions.online/

#### PID control
https://udacity-reviews-uploads.s3.amazonaws.com/_attachments/41330/1493863065/pid_control_document.pdf 

#### Deadband
Notes in Slack from: Faraz Khan [12 days ago] <br>
@etendue the way im using this is a happy place for the PID controller to go to when it goes negative. So let the PID controller vary from -1 to 1 but in the range -0.2 to 0 (which we'll call deadband) we just apply 0 throttle and brake and let the car coast (since engine/world braking would slow the car down anyways). This helps prevent extremely jerky flip flopping of gas-brake<br>
from: David Moriano [6 days ago] <br>
If you are calculating the acceleration of the car that’s what you will use to compute the torque (torque = mass * accel * wheel radius). But if the acceleration is in the deadband, you make the torque zero

https://www.google.com/patents/US20060001314 also makes reference to deadband: "the brake pedal further comprises a connector for connecting the brake pedal to the friction brake system, the connector defines the deadband range wherein brake pedal displacement is not transmitted to the friction brake system, and a second range outside the deadband range wherein brake pedal displacement is transmitted to the friction brake system."

See also: https://en.wikipedia.org/wiki/Deadband

https://engineering.stackexchange.com/questions/6576/what-do-you-call-the-difference-between-the-on-and-off-temperatures-in-a-simple