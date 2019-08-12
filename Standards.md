This page documents all of the standards used by SwerveLibrary code, including units, reference frames, and nomenclature.

# Units
The following units should be used throughout the code whenever possible in order to avoid confusion with unit conversions. Sorry metric fans...

* Feet
* Seconds
* Degrees
* Pounds
* Volts
* Amps

This applies to compound units as well (i.e. use foot-pounds instead of newton-meters, **degrees per second instead of rpm**, etc.

Percent is also a "unit" that is commonly used when referring to things like voltage. In general, this term usually means a value ranging from -1 to 1, where -1 corresponds to -MAX_VALUE and 1 corresponds to MAX_VALUE.

# Reference Frames
Reference frames describe the orientation of the coordinate system that is in use. This is an important concept in robotics, where there can be many mechanisms all moving relative to each other, and sensors/libraries in use which do not agree on things like which way is forwards. In this code, the following reference frames are defined:

The _robot coordinate frame_ is defined with the origin at the center of the robot. The positive y-axis always points towards the front of the robot.

The _field coordinate frame_ is defined in reference to where the driver should be standing on one side of the field. The positive y-axis points in the direction the driver is facing. The origin of this coordinate frame is currently defined by the user of this library.

The _module coordinate frames_ are defined at the pivoting center of each module. When a positive voltage is applied to the wheel, it applies a force on the carpet in the positive y-axis direction.

For all of these reference frames, an angle of 0 degrees is defined as pointing in the direction of the positive y-axis, increasing positively in the counter-clockwise direction and negatively in the clockwise direction. The positive x-axis is at -90 degrees.

# Nomenclature

When talking about swerve, there can be a lot of confusion about which reference frame is being talked about (i.e. is an angle of 90 degrees talking about the robot, field, or module coordinate frame). To try and avoid confusion, this library uses the terms "wheel speed" and "azimuth" for module speed and angle, "translation" and "rotation" for robot linear and angular movement, and "position" and "heading" for field centric location and angle.