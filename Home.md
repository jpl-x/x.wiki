# xWiki

This is the wiki for the X navigation framework.

X is powered by a generic C++ library for real-time robot navigation using visual, thermal, range, solar, GPS and inertial measurements. It also includes executables for [ROS](https://www.ros.org/), a point-based simulator and a plotting framework.

## Highlights

*  [Extended Navigation Capabilities for a Future Mars Science Helicopter Concept](https://ieeexplore.ieee.org/document/9172289) (IEEE Aerospace '20).
*  [Thermal-Inertial Odometry for Autonomous Flight Throughout the Night](https://ieeexplore.ieee.org/document/8968238) (IROS '19)


## System Requirements
X is maintained for:
*  Ubuntu LTS 16.04, 18.04. 20.04;
*  ROS Kinetic, Lunar, Melodic, Noetic;
*  x86 and ARM architectures.


## Documentation

### Active X repositories

*  The [X library](the-x-Library): a C++ library which contains EKF, VIO, and vision modules.

*  [x_vio_ros](xvio-ros): a ROS wrapper the xVIO module of the X library.


### External dependencies

The [x_external](https://fornat1.jpl.nasa.gov/x/x_external) group includes the source code for the external dependencies of the X framework which are not available as Ubuntu packages.

*  [x_opencv3_catkin](https://fornat1.jpl.nasa.gov/x/x_external/x_opencv3_catkin): a catkin wrapper for OpenCV 3 from source, if desired. Otherwise, X will natively link to the OpenCV 3 or 4 system install coming with Ubuntu.

### Archives

Deprecated or unused projects are archived in Gitlab. They become read-only, unless their owner decides to unarchive them.



## Contributing

*  [Coding guidelines](coding-guidelines)

*  Naming:

   *  Software modules within the X framework should be named after the core function that they perform, after the prefix `x`. Examples are xVIO, xEKF, xSim, etc. This pattern not only enables clear and unique names, but also good branding for the framework.

    *  All repositories including including code done for the X framework should start with the prefix `x_`, even if it is just one branch forked from an open-source repo, e.g x_opencv3_catkin. This serves to quickly identify any project which has X code in it, and avoid accidental deletion.