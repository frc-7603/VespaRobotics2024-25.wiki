# About

It is entirely possible to simulate robot code from the FRC VSCode. This works on all platforms.

### Information Wepbages: 
You can find all information on the simulating the robot code [here](https://github.com/Vespa-Robotics-7603/VespaRobotics2024-25/wiki/Data-Collection)

**This wiki page is a WIP!**

# Running the simulator

From the FRC VSCode, open the command palette by clicking on the WPILib icon or pressing Ctrl+Shift+P (or Cmd+Shift+P for macOS/Darwin systems). Search for "simulate robot code", and run it. Make sure you click the Sim GUI option if you want an option that works on all platforms. It is possible to use the real DriverStation to control the robot if you use Windows NT.

## NOTE:
You must have desktop support enabled to run the simluator GUI. If you are creating the file with the intention of running the simulator GUI, there will be an optional checkbox at the bottom that says "Enable Sim GUI". Ensure that it is it selected. If you have a file that has already been created without the Sim GUI enabled, simply open command pallet and type in "Change Desktop Support Enabled Setting" and select the option. Change the state to "true".

# How to simulate robot code

After opening, you will be greeted with a very confusing panel. The first step is to drag the keyboard 0 thing into the joystick 0 box. Make sure to do any adjustments to the keyboard settings if you wish to do so.

### Robot code compilation issues:
Some robot libraries will not while the robot is being simulated. To check if the robot is NOT being simulated, you can use the RobotBase.isReal() property.