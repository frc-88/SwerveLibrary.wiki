Each module needs a location to be specified in the config file. 

The location is the robot reference frame as defined in [Coordinate-systems#Robot-coordinates](https://github.com/frc-88/SwerveLibrary/wiki/Coordinate-systems#robot-coordinates). In short, the positive x-axis points towards the front of the robot, and the positive y-axis points towards the left. The origin of the coordinate system is determined by the user, but it is recommended to be the center of the robot.

The location of the module must be given in inches along the x/y axis to the "swerve axis", which is the point that the module steers around.

# Rectangle example

Almost all swerve drives will have 4 modules arranged in a rectangle. Let's say that the robot is longer than it is wide, with the left modules' swerve axis 20 inches away from the right modules' and the front modules' swerve axis 25 inches away from the back modules. The 4 modules would have a location defined as follows:

* Front Left: `location-inches = { x = 12.5, y = 10 }`
* Front Right: `location-inches = { x = -12.5, y = 10 }`
* Back Right: `location-inches = { x = -12.5, y = -10 }`
* Back Left: `location-inches = { x = 12.5, y = -10 }`

# Note about Diff Swerve 2021

In a standard setup of Diff Swerve 2021 using the provided mounting hardware, the distance from the steering axis to either edge of the frame perimeter is 2.925 inches. You can use this to calculate the position of the swerve axis. For a 25 wide by 30 long robot, the x locations will be `+1 (30/2 - 2.925) = +/- 12.075` and the y locations will be `+/- (25/2 - 2.925) = +/- 9.575`.
