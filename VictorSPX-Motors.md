# VictorSPX Motors (WIP)

In our robot, we use only the VictorSPX motor controller to control the motors, which is used primarily for the wheels. Knowledge about the hardware itself is not expressly required for programming the motors and controlling them.

**Information here may be a bit experimental (except Phoenix 5 speed), so be cautious when using information from this page.**

## Defining a motor (Phoenix 5, may be deprecated)

When defining a motor (in Java), you must instantiate a VictorSPX class, with the device number. The two left motors are 1 and 2, while the two right motors are 3 and 4.

`VictorSPX motor = new VictorSPX(int device_number);`

You will usually have to define 4, 2 for left and 2 for right motors. Name your variables accordingly, and make them accessible to all methods within the "Robot" class (eg. Use private keyword).

## Defining a motor (No Phoenix 5)

Same as Phoenix 5, except with the PWMVictorSPX class.

`PWMVictorSPX motor = new PWMVictorSPX(int channelnumber);`

The channels appear to be 1, 2, 3, and 4 again with the same configurations as the device numbers.

# Speed control

Both classes have a .set() method. The .set() method can set the speed as a percent, from -1 (reverse, 100%) to 1 (forward, 100%). 0 will stop the motor. 

### Phoenix 5

With Phoenix 5's version, .set() accepts 2 arguments: The control mode and the percent. You usually want to use ControlMode.PercentOutput.

`motor.set(ControlMode.PercentOutput, double speed);`

### PWMVictorSPX

With the PWMVictorSPX class, .set() simply accepts it directly.

`motor.set(speed);`

You can also get the current speed by using the .get() method, as a double.

`motor.get();`

### **IMPORTANT INFORMATION**

With both, you **must** make the left/right speed **negative** of the other speed. This is because **without** it, the robot can **implode** on itself. Usually, you make the right motor speed inverse of the left motor speed.

## Other Useful Methods (Phoenix 5)

### Inversion

`motor.setInverted(boolean invert);`

Should invert the direction of the motor.

`motor.getInverted();`

Gets the state of the inversion.

## Have the same output as another motor

`motor.follow(othermotor);`

Make the motor have the same output (speed) as another motor. Useful for synchronizing left and right motors.

## Other Useful Methods (PWMVictorSPX)

### Inversion

`motor.setInverted();`

Should invert the direction of the motor.

`motor.getInverted();`

Gets the state of the inversion.

## Have the same output as another motor

`motor.addFollower(othermotor);`

Make the motor have the same output (speed) as another motor. Useful for synchronizing left and right motors.

### Disable motor

`motor.disable();`

Disables the motor. It is currently unknown how to reenable it.

### Stop motor

`motor.stop();`

Stops the motor. Could potentially be started again by using .set().

## Sources

https://store.ctr-electronics.com/products/victor-spx
https://github.wpilib.org/allwpilib/docs/release/java/edu/wpi/first/wpilibj/motorcontrol/PWMMotorController.html#set(double)
https://api.ctr-electronics.com/phoenix/release/java/com/ctre/phoenix/motorcontrol/can/VictorSPX.html

