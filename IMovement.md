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

This set of methods is used for basic movement in a 3D environment.

### SetPitch

SetPitch sets the drones angle on the y-axis for pitch. best shown in the animation bellow.

### SetYaw
### SetRoll
### SetThrottle

## Complex movement

This set of methods is used for more complex movements that are mostly a combination of basic movements.

### TakeOff
### Land
### ReturnHome

## Motor controls

This set of methods is used for controlling the motors of the drone.

### TurnEngineOn
### TurnEngineOff


