There are 3 main coordinate systems utilized in this library. In all of them, the basic principle is that the positive x-axis points forwards and the positive y-axis points left. As expected, the positive x-axis is at 0 degrees, and angles increase in the counterclockwise direction.

## Field Coordinates

The field coordinates are defined relative to the driver. The positive x-axis points away from the driver. The origin of this reference frame is current not defined.

## Robot Coordinates

The robot coordinates are defined with the positive x-axis pointing towards the front of the robot. The origin of the robot is whatever origin the user decided on when defining the locations of the modules in configuration. It is recommended that this be the center of the robot.

## Module Coordinates

Like robot coordinates, module coordinates are defined with the positive x-axis pointing towards the front of the robot. The origin in this case is the "swerve axis" of the module, which is the point that the module steers around.

# A note on units

Unless otherwise specified, the preferred units for this library are feet and degrees. Sorry metric fans.