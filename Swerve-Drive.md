# Swerve Requirements
The swerve project creator and [swerve API](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/tuner-swerve/index.html) have several limitations. These limitations are in place to maximize performance and improve maintainability.

* Only Phoenix 6 supported hardware (e.g. TalonFX, CANcoder, Pigeon 2.0).
* 8 TalonFX (4 steer, 4 drive)
* 4 CANcoder (4 steer)
* 1 Pigeon 2.0
* Requires Phoenix 6 software released for year 2024 or newer.
* Firmware version should begin with 24.X
* Ensure Tuner shows server version as “2024” or newer
* Temporary diagnostic server (or an existing 2024 robot project) must be running and Tuner should be connected to the robot.
* This allows the generator to perform it’s setup and auto-calibration routines
