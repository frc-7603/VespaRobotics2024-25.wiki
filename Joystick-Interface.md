# Joystick Interface (WIP)

The joystick is a USB joystick which has many buttons which can be mapped in code. It is usually connected to the computer with DriverStation, and controls the robot remotely over its network.

## Defining a joystick

Firstly, import the joystick class from the edu.wpi.first.wpilibj package.

`import edu.wpi.first.wpilibj.Joystick;`

Then, instantiate its class.

`public static Joystick mainJoystick = new Joystick(0);`

The number inside is the port number. In our case, it is port 0.

## Using a joystick

### Getting directions in which it has been pushed

To get the directions, simply use the .getRawAxis() method with the axis number. Axis 0 is y, axis 1 is x.

`double yaxis = mainJoystick.getRawAxis(0); // Forwards/Backwards`

`double xaxis = mainJoystick.getRawAxis(1); // Side to side`

The y-axis is forwards and backwards, while the x-axis is sideways (robot turning). The values are percent values of how much the joystick is moved towards the edge. This could theroretically be plugged directly into the motors (as the format is the same), however, it is best to set a dead spot due to drift.

`Code for dead spot coming soon`

### Getting button press events

To get whether or not a button is pressed, use the .getRawButtonPressed() method with the button number.

`boolean buttonPressed = mainJoystick.getRawButtonPressed(int buttonnumber)`

The button numbers are labeled directly on the joystick. This can be used within an if statement.





