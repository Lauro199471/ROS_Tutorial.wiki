![qt_logo](https://user-images.githubusercontent.com/13907836/37570512-e266e870-2aad-11e8-85c5-bfa2d6542159.png)
![logo-ros-robot-operating-system1-687x241](https://user-images.githubusercontent.com/13907836/37570523-019a6f6e-2aae-11e8-9cc5-cf32390d9627.jpg)
# Prerequisite
Download QT ROS Plug-in([Download Link](https://ros-industrial.github.io/ros_qtc_plugin/_source/How-to-Install-Users.html))

In order to make QT and ROS communicate we need to download support packages 
1) `sudo apt-get install ros-kinetic-qt-create`

2) `sudo apt-get install ros-kinetic-qt-build`

Then do a `sudo apt-get upgrade` & `sudo apt-get update`. Finished.

# Create QT Package 
Clone "lauro-gui" package into your workspace and edit the package name in the CMAKE and XML file