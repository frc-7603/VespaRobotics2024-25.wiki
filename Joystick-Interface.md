# Joystick Interface (WIP)

The joystick is a USB joystick which has many buttons which can be mapped in code. It is usually connected to the computer with DriverStation, and controls the robot remotely over its network.

## Defining a joystick

Firstly, import the joystick class from the edu.wpi.first.wpilibj package.

```java
import edu.wpi.first.wpilibj.Joystick;
```

Then, instantiate its class.

```java
public static Joystick mainJoystick = new Joystick(0);
```

The number inside is the port number. In our case, it is port 0.

## Using a joystick

### Getting directions in which it has been pushed

To get the directions, simply use the .getRawAxis() method with the axis number. Axis 0 is y, axis 1 is x.

```java
// Y-Axis: Forwards and Backwards
double yaxis = mainJoystick.getRawAxis(0);
// X-Axis: Side to side
double xaxis = mainJoystick.getRawAxis(1); 
```

The y-axis is forwards and backwards, while the x-axis is sideways (robot turning). Negative y-axis is backwards, Negative x-axis is left. This is similar to a standard cartesian plane ("graph"). The values are percent values of how much the joystick is moved towards the edge. This could theroretically be plugged directly into the motors (as the format is the same), however, it is best to set a dead spot due to drift. 

The code below is code that runs stuff only if the joystick's percentage is 0.1 in either direction

```java
// Only run if the y-axis percentage is more than 0.1 in either direction
if (yaxis > -0.1 && yaxis < 0.1){
  // Run code such as setting speed
}

// Only run if the x-axis percentage is more than 0.1 in either direction
if (xaxis > -0.1 && xaxis < 0.1){
  // Run code such as setting speed
}
```

### Getting button press events

To get whether or not a button is pressed, use the .getRawButtonPressed() method with the button number.

```java
boolean buttonPressed = mainJoystick.getRawButtonPressed(int buttonnumber);
```

The button numbers are labeled directly on the joystick. This can be used within an if statement (eg. If you want an emergency stop, you can check for a specific button being pressed).
