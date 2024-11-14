AprilTags are a system of visual tags developed by researchers at the University of Michigan to provide low overhead, high accuracy localization for many different applications.

In the context of FRC, AprilTags are useful for helping your robot know where it is at on the field, so it can align itself to some goal position.

AprilTags are conceptually similar to QR Codes, in that they are a type of two-dimensional bar code. However, they are designed to encode far smaller data payloads (between 4 and 12 bits), allowing them to be detected more robustly and from longer ranges. Further, they are designed for high localization accuracy— you can compute the precise 3D position of the AprilTag with respect to the camera.

ARToolkit is very similar in objective to AprilTags, though as our technical papers show, AprilTag outperforms ARToolkit in terms of detection rates and accuracy.

Inside Vespa Robotics, we would use 3D tracking, instead of 2D, according to the AprilTags lesson we had.

AprilTags have been in development since 2011, and have been refined over the years to increase the robustness and speed of detection.

Additional information about the tag system and its creators [can be found on their website](https://april.eecs.umich.edu/software/apriltag). 

Application to [FRC](https://docs.wpilib.org/en/stable/docs/software/vision-processing/apriltag/apriltag-intro.html#application-to-frc)
