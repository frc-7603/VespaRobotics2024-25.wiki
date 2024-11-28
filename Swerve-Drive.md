# Swerve Requirements
The swerve project creator and [swerve API](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/tuner-swerve/index.html) have several limitations. These limitations are in place to maximize performance and improve maintainability.


The Swerve Project Generator is a tool often used for configuring and creating swerve-drive robot projects, particularly in robotics competitions like FRC.

# Creating your Project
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
1. Open your IDE (e.g., VS Code) and ensure the WPILib extension is installed.
2. Use the **WPILib Command Palette** to create a new project:
   - Select "Create a New Project."
   - Choose "Swerve Drive" as the project template.
   - Configure the project name and team number.
