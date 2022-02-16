IMovement is an interface that implements a set of methods used to send movement commands to the drone. The methods used in the class can be see in the photo below.

*class photo placeholder*

The nine methods that the interface implements have been selected by observing various SDK documentations of different drone manufacturers such as DJI and Parrot. The links to their documentation can be seen bellow.

[DJI SDK Documentation](https://developer.dji.com/api-reference/android-api/Components/FlightController/DJIFlightController_DJIVirtualStickFlightControlData.html)

[Parrot SDK Documentation](https://developer.parrot.com/docs/refdoc-android/index.html)

# Methods

In this sections each method will be explained in more detail. These methods are separated into three types, the **Basic movement** methods, the **Complex movement** methods and the **Motor control** methods.

## Basic movement

This set of methods is used for basic movement in a 3D environment. The photo bellow shows the 3D coordinate system relative to a drone and its basic movements.

![](https://devusa.djicdn.com/images/flightController-concepts/altitude-7e757661b6.png)

### _SetPitch_

SetPitch sets the drones angle on the y-axis for pitch, pitch can be easily explained as rotation needed for the drone to move forwards or backwards. Best shown in the animation bellow.

![](https://devusa.djicdn.com/images/flightController-concepts/pitchAxisGif-29dd582530.gif)

### _SetRoll_

SetRoll sets the drones angle of the x-axis for roll, roll can be easily explained as rotation needed for the drone to move left or right. Best shown in the animation bellow.

![](https://devusa.djicdn.com/images/flightController-concepts/rollAxisGif-23ffa61b3d.gif)

### _SetYaw_

SetYaw sets the drones angle of the z-axis for the yaw, yaw can be easily explained as the rotation needed to change the drones heading. Best shown in the animation bellow.

![](https://devusa.djicdn.com/images/flightController-concepts/yawAxisGif-4edf7082d0.gif)

### _SetThrottle_

SetThrottle sets the drones thrust from the propulsion system, or to put it simply, its relative elevation. Relative elevation is elevation in meters relative to the drones take off position, that position is considered 0. Best shown in the animation bellow.

![](https://devusa.djicdn.com/images/flightController-concepts/throttle-8473e3dd5b.gif)

## _Complex movement_

This set of methods is used for more complex movements that are mostly a combination of basic movements.

### _TakeOff_

TakeOff turns on the drones engines and elevates it to a relative height of 1.6 meters, the drone then hovers in place.

### _Land_

Land lowers the drones elevation until lands, turning off the motors when the drone stops flying.

### _ReturnHome_

ReturnHome returns the drone to its lift off location, finding the safest and shortest rout to it, landing the drone and turning off the motors.

## _Motor control_

This set of methods is used for controlling the motors of the drone.

### _TurnEngineOn_

Turns on the drones engines and starts the propellers rotation.

### _TurnEngineOff_

Turns off the drones engines and stops the propellers rotation.


