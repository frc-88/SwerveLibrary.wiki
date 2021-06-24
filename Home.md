Welcome to the SwerveLibrary wiki!

# Installation

To install, simply add the following line to the dependencies section of build.gradle

```groovy
dependencies {
    // WPILIB autofills this section with some code. Do not delete it.
    
    compile "io.github.frc-88:swerve:0.1.0"
}
```

At this time, in order for the library to work, you must have _both_ the pheonix and rev-robotics
vendor dependencies installed. See [the instructions from WPILIB](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html)
on how to do this.

# Configuration

SwerveLibrary is configured using a [toml](https://toml.io) file. This file should be placed in the `src/main/deploy` directory of the robot project, where it will be automatically transferred and updated on the robot when code is deployed.

For information on how to write the config file, see the configuration page.

# Construction

The `SwerveController` class is the interface for accessing all of this library's functionality. It is instantiated by passing in the name of the configuration file.

```java
SwerveController swerveController = new SwerveController("swerve.toml");
```

It is possible to pass a [SwerveGyro](https://javadoc.io/doc/io.github.frc-88/swerve/latest/frc/team88/swerve/gyro/SwerveGyro.html) into the constructor rather than specifying the gyro in the config file. This is useful if your code uses functions of the Gyro that are not accessible through the `SwerveGyro` interface.

```java
AHRS navx = new AHRS(Port.kMXP);

// The NavX class is a part of SwerveLibrary and implements from SwerveGyro.
SwerveGyro swerveGyro = new NavX(navx);

SwerveController swerveController = new SwerveController("swerve.toml", swerveGyro);
```

# Updating

The key method for `SwerveController` is `update()`. It does most of the computation, issues commands to motors, updates NetworkTables, and anything else that needs to happen on every code cycle. Because it is applying the controls specified by other methods, it is recommended that it is called at the end of the loop of code. In `TimedRobot`, this can typically be accomplished by placing it at the end of `RobotPeriodic()`. For command-based code, the example project shows the recommended method for doing this.
