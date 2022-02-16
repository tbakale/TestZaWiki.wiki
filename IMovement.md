IMovement is an interface that implements a set of methods used to send movement commands to the drone. The methods used in the class can be see in the photo below.

*photo placeholder*

The nine methods that the interface implements have been selected by observing various SDK documentations of different drone manufacturers such as DJI and Parrot. The images showing the methods and the links to their documentation can be seen bellow.

*photo 1*
link 1

*photo 2*
link 2

# Methods

In this sections each method will be explained in more detail.

## Basic movement

This set of methods is used for basic movement in a 3D environment. The photo bellow shows the 3D coordiante system relative to a drone and its basic movements.

![](https://github.com/foivz/pi21-lignjatov-kdragicev-tbakale/blob/documentation/Documentation/PrikupljanjePodatakaUMLKlasa.png)

### SetPitch

SetPitch sets the drones angle on the y-axis for pitch, pitch can be easily explained as rotation needed for the drone to move forwards or backwards. Best shown in the animation bellow.

### SetRoll

SetRoll sets the drones angle of the x-axis for roll, roll can be easily explained as rotation needed for the drone to move left or right. Best shown in the animation bellow.

### SetYaw

SetYaw sets the drones angle of the z-axis for the yaw, yaw can be easily explained as the rotation needed to change the drones heading. Best shown in the animation bellow.

### SetThrottle

SetThrottle sets the drones thrust from the propulsion system, or to put it simply, its relative elevation. Relative elevation is elevation in meters relative to the drones take off position, that position is considered 0. Best shown in the animation bellow.

## Complex movement

This set of methods is used for more complex movements that are mostly a combination of basic movements.

### TakeOff
### Land
### ReturnHome

## Motor controls

This set of methods is used for controlling the motors of the drone.

### TurnEngineOn
### TurnEngineOff


