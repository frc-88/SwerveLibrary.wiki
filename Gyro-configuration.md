Configuring a gyro is optional. You may choose to instead pass a SwerveGyro object to the SwerveController constructor in code. See [Home#Construction](https://github.com/frc-88/SwerveLibrary/wiki#construction) for details.

The gyro is configured in the `gyro` table.

There are currently 2 templates available for gyros.

## NavX

### Template string 

`"navx"`

### Keys

| Key | Description | Required? | Valid values | Default value (if applicable) |
| --- | --- | --- | --- | --- |
| port-type | The protocol used for communication | yes | One of ["SPI", "I2C", "Serial"] | |
| port | The identifier for the port | yes | The name of the WPILib enum for that port ([SPI](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/SPI.Port.html), [I2C](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/I2C.Port.html), [Serial](https://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/SerialPort.Port.html)) | |

### Example

```toml
[gyro]
template = "navx"
port-type = "I2C"
port = "kMXP"
```

## Pigeon IMU

### Template string 

`"pigeon"`

### Keys

| Key | Description | Required? | Valid values | Default value (if applicable) |
| --- | --- | --- | --- | --- |
| port-type | The protocol used for communication | yes | One of ["TalonSRX", "CAN"] | |
| id | The CAN ID for either the Pigeon itself or the Talon it is connected to | yes | An integer between 0 and 63 inclusive | |

### Example

```toml
[gyro]
template = "pigeon"
port-type = "CAN"
port = "0"
```

