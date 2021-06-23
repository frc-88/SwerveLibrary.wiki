All commonly used azimuth sensors in FRC do not have any way to mechanically line up their zero point. Because of this, an offset for each module needs to be configured.

Doing this requires lining up all modules so that they are pointing towards the front of the robot. Precision during this process will improve the performance of your swerve drive. `SwerveController.setBrakeEnabled()` can be used to make turning the modules easier if the robot is on while this is happening.

Follow these steps to do the calibration.

1. Deploy code to the robot with all offsets set to 0
2. Make sure the modules are lined up
3. Using the NetworkTables viewer of your choice, read the `swerveLibrary.modules.<moduleId>.azimuthPosition` value for each module. The <moduleId> is determined by the order of the modules in the config.
4. Insert the azimuth value from NetworkTables as-is into the offset field. Include 1-2 digits past the decimal.

# Alignment with Diff Swerve 2021

The following guide is for aligning the modules on Diff Swerve 2021, although some of the advice is relevant to all swerve drives.

A Diff Swerve 2021 module is facing forwards when the bevel gear is pointing towards the left of the robot.

1. Get the bevel gears on all modules roughly aligned to the left side of the robot
2. Take a rigid bar (i.e. aluminum square tube) and hold it on the right side (i.e. the non gear side) of the two left wheels. It won't fit flat because you don't have the left wheels aligned just so yet
3. Go back and forth between the front left and rear left wheels, adjusting the azimuth of each to make the AL Bar to sit flat against the right side of each wheel in turn
4. Continue adjusting front/back/front/back until the bar sits flush against the sides of both the front and back wheels
5. Repeat steps 2-4 for the right two wheels