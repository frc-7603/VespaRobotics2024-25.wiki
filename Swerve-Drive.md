# Swerve Drive

Swerve drive is a way of moving the robot that involves moving wheels composed of 2 parts: a motor that turns the direction of the wheel and a motor that drives the wheel. This allows the robot to have 2 dimensional movement which can make the robot execute tasks more efficiently because time does not need to be wasted turning the robot.

Swerve drive wheels have 3 parameters:
* Move, or "translate", in any direction 
* Turn without moving
* Turn while simultaneously moving

# Information Related to the Usage of Swerve Project Creator
"The swerve project creator and [swerve API](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/tuner-swerve/index.html) have several limitations. These limitations are in place to maximize performance and improve maintainability."


The Swerve Project Generator is a tool often used for configuring and creating swerve-drive robot projects, particularly in robotics competitions like FRC.

# Swerve Requirements
Before starting your swerve project, ensure the following requirements are met:

- **Programming Environment**: Installed IDE (e.g., VS Code with WPILib extension for FRC projects).
- **Hardware Setup**:
  - Swerve drive modules (e.g., MK4, MK4i).
  - Motor controllers (e.g., TalonFX, Spark MAX).
  - Gyroscope sensor (e.g., Pigeon, NavX).
- **Libraries and Dependencies**:
  - WPILib libraries installed.
  - Vendor libraries (CTRE Phoenix, REVLib, etc.).

# Creating Your Project
1. Open your IDE (e.g., VS Code WPILib) 
2. Use the **WPILib Command Palette** to create a new project:
   - Select "Create a New Project."
   - Choose "Swerve Drive" as the project template.
   - Configure the project name and team number.

# Configuring Modules
Once the base project is created:

1. **Module Configuration**:
   - Identify your swerve module type (e.g., SDS MK4).
   - Input parameters like gear ratios, wheel diameter, and motor IDs.

2. **CAN Bus Setup**:
   - Assign unique IDs to motor controllers for drive and steering.
   - Configure CAN-based gyroscope.

3. **Coordinate Frame**:
   - Define the robot’s coordinate frame for field-centric control.
   - Set the gyro's heading to align with the field at initialization.

# The ChassisSpeeds Class

The `ChassisSpeeds` object represents the speeds of a robot chassis. This struct has three components:

- `vx` : The velocity of the robot in the x (forward) direction. Ve+ = Forward, Ve- = Backwards.

- `vy` : The velocity of the robot in the y (sideways) direction. Ve+ = Left, Ve- = Right.

- `omega` : The angular velocity of the robot in radians per second.

Ex. `ChassisSpeeds VarName = new ChassisSpeeds(3.0, -2.0, Math.PI);`
- Moves 3m per second forward, 2m per second right, rotating counter clockwise π rad (180°) 

The static `ChassisSpeeds.fromFieldRelativeSpeeds` takes angles relative to the starting position of the robot as opposed to the current position of the robot.

# Swerve Drive Kinematics

**Kinematics:** Use of velocities and vectors to move the robot.

`SwerveModuleState`: Contains information on the velocity and angle a single module of the swerve drive. The constructor takes in two arguments, the velocity of the wheel on the module (m/s), and the angle of the module (Rad).

`SwerveDriveKinematics` : Class that converts between `ChasisSpeeds` object and `SwerveModuleState`. The constructor takes 2 or more arguments and takes the 2d location of the modules.

# Swerve Drive Odemetry

**Odometry:** Use of sensors to estimate the robots position.

`SwerveDriveOdometry` : Class that handles odometry, configuration, & control of drivetrain 
** Class requires the following mandatory arguments:
* SwerveDriveKinematics
* Rotation2d (Angle reported by gyroscope)
* SwerveModulePosition (Initial Position of swerve modules)


***

Link to [CTR](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/tuner-swerve/index.html)

Link to [Swerve Drive doc](https://compendium.readthedocs.io/en/latest/tasks/drivetrains/swerve.html)

Link to [FRC doc] (https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-kinematics.html)