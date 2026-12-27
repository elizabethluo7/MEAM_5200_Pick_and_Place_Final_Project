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

## Hardware trials

| Task | Grasped | Successfully stacked |
| --- | ---: | ---: |
| Stationary blocks | 24 of 28 | 24 of 28 |
| Moving blocks | 6 of 7 | 2 of 7 |

We stacked all four stationary blocks in three of seven runs. Every stationary block we picked up made it onto the stack. Pose estimates were less reliable near the edge of the camera view, so we adjusted the observation pose and approached vertically.

The rotating platform exposed a different problem. Visual detections sometimes dropped out, so we moved to a known interception pose and waited for a block. We caught six blocks, but only two stayed on the stack. Releasing a block too high could destabilize the tower.

Course policy limits source code sharing. This page documents the project and hardware demonstration.
