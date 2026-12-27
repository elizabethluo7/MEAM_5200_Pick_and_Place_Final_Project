# Picking and stacking moving blocks with a Franka Panda

**MEAM 5200 · University of Pennsylvania · Python, ROS, AprilTags**

Our team built an autonomous arm that stacked **all four stationary blocks** and also grasped and stacked blocks from a rotating platform during a timed hardware challenge.

![Franka Panda grasping and stacking stationary blocks](videos/static.gif)

## From detection to grasp

The camera observes AprilTags on the blocks. We use the estimated block poses to choose a grasp, solve for the arm configuration with inverse kinematics, and plan a path to the stack. A rotating platform adds a timing problem. The block moves between the camera observation and the moment the gripper closes.

## My contributions

- Built the stationary block pipeline from detection through placement.
- Calibrated camera offsets on physical arms and adjusted observation poses to improve localization. I made the calibration easy to repeat when switching robots.
- Tuned grasp timing and arm motion to intercept moving blocks.
- Reused fixed poses where the geometry was predictable, reducing repeated inverse kinematics calculations.

## What changed on hardware

A pose that worked in simulation could miss the block on the physical arm. Camera calibration and observation angle both affected the grasp target. For the rotating platform, I also had to account for how long the arm took to reach that target. Those two problems called for different adjustments, even though both could look like a missed grasp.

Course policy limits source code sharing. This page documents the project and hardware demonstration.
