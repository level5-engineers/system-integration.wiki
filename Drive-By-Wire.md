#### Simulator Braking

Below, we investigate the torque and percent modes of braking in the simulator in preparation for drive-by-wire. First, let's take a look at what happens when we do not apply any braking whatsoever and let air-resistance and tire friction naturally slow the vehicle.

---
##### Coasting to a stop
![Coast](https://raw.githubusercontent.com/level5-engineers/assets/master/images/braking/Coast.PNG)

Above is the behavior of no braking and no throttle, coasting from 10 meters per second (36kph, 22.37mph) until stopped. This is frictional braking only. The x-axis is the number of frames at 50 FPS (frames per second).

---
##### Torque Braking Mode

OK, so what happens when we brake with full force in torque mode? It appears that we can stop in less than three seconds with a braking distance of 13.9 meters. This is an acceleration of -3.3333 m/s<sup>2</sup>. However, due to randomization in the simulator, the same experiment can yield a measure of 6 seconds over 26.0 meters.

![Maximum torque braking](https://raw.githubusercontent.com/level5-engineers/assets/master/images/braking/Brake-torque3412.PNG)

For reference, above we used the TORQUE_MAX value of 3412.0 for maximum braking in the torque mode: `bcmd.pedal_cmd_type = BrakeCmd.CMD_TORQUE`

---
##### Percent Braking Mode

Next, we switch to percent braking, `bcmd.pedal_cmd_type = BrakeCmd.CMD_PERCENT`, in which we brake by specifying a percentage of braking rather than using a torque value. This type of braking is supposed to have a range of 0.0 to 1.0 according to the Dataspeed specification. Is braking using the percent mode more consistent? Does it even work properly? We were not achieving a satisfactory braking effect when we cursorily attempted values of 0.8 or 0.5 in this mode.

![Braking at percent=1.0](https://raw.githubusercontent.com/level5-engineers/assets/master/images/braking/Brake-percent1.0.PNG)

Above, with a value of 1.0, we should see maximum braking: yet it is far from the torque reference. Maybe someone meant values 0.0 to 100.0. So let's try using a value of 100.0.

![Braking at percent=100.0](https://raw.githubusercontent.com/level5-engineers/assets/master/images/braking/Brake-percent100.0.PNG)

Above, with a value of 100.0, we see better stopping distance, but we're not quite there yet. What if we multiply by 10?

![Braking at percent=1000.0](https://raw.githubusercontent.com/level5-engineers/assets/master/images/braking/Brake-percent1000.0.PNG)

There it is! A percentage of 1000.0 is needed to perform maximum simulator braking in percent mode. Several experiments in the percent mode yielded variance in braking time and distance similar to the torque mode.