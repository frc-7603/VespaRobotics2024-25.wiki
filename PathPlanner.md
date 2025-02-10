

# Overview
This system uses Bézier curves for precise path shaping, with a holonomic mode that separates rotation from movement direction. It features real-time path previews, event markers for triggering actions, and modular routines for autonomous tasks. The system includes automatic saving, file management, and a robot-side vendor library for custom path commands. It supports full autonomous command generation with PathPlannerLib's auto builder and real-time telemetry. Additionally, it offers hot reload for updates without redeploying code and automatic pathfinding using AD* in PathPlannerLib.

# Robot Config
![image](https://github.com/user-attachments/assets/0ac0b791-ba3c-406b-8228-90255c29f417)

## Robot Mass
Mass of robot. Max 150kg.

## Robot MOI
**MOI**: The moment of inertia is defined as the ratio of the net angular momentum of a system relative to its angular velocity around a principal axis. 

Can be calculated via a cad software.

## Bumper Config
**Bumper Width**: Width Of Robot's Bumper (in meters)

**Bumper Length**: Length of Robot's Bumper (in meters

**Bumper Offset X**: Distance of the center of the bumpers from the center of the robot along the X axis (Positive values: bumper is forward of robot center)

**Bumper Offset Y**:  Distance of the center of the bumpers from the center of the robot along the Y axis (Positive values: bumper is left of robot center)

## Module Config Options

**Wheel Radius**: Radius of the drive wheels (in meters). Can be measured or listed wherever it was purchased from.

**Drive Gearing**: Gear reduction from the motor to the wheels. This value should be greater than 1 

**True Max Drive Speed**: True maximum speed of the robot while driving under load (in m/s)



# Auto Builder Parameters        
```java
Supplier<Pose2d> poseSupplier, 
Consumer<Pose2d> resetPose, 
Supplier<ChassisSpeeds> robotRelativeSpeedsSupplier, 
Consumer<ChassisSpeeds> output, 
PathFollowingController controller, 
RobotConfig robotConfig, 
BooleanSupplier shouldFlipPath, 
Subsystem... driveRequirements
```
# More info
Link to [PathPlanner](https://pathplanner.dev/robot-config.html)
