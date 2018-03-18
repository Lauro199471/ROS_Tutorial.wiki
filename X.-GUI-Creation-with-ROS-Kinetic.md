![qt_logo](https://user-images.githubusercontent.com/13907836/37570512-e266e870-2aad-11e8-85c5-bfa2d6542159.png)
![logo-ros-robot-operating-system1-687x241](https://user-images.githubusercontent.com/13907836/37570523-019a6f6e-2aae-11e8-9cc5-cf32390d9627.jpg)
# Prerequisite
Download QT ROS Plug-in([Download Link](https://ros-industrial.github.io/ros_qtc_plugin/_source/How-to-Install-Users.html))

In order to make QT and ROS communicate we need to download support packages 
1) `sudo apt-get install ros-kinetic-qt-create`

2) `sudo apt-get install ros-kinetic-qt-build`

Then do a `sudo apt-get upgrade` & `sudo apt-get update`. Finished.

# Create QT Package 
CD into your workspace/src and open in terminal.
![screenshot from 2018-03-18 13-17-15](https://user-images.githubusercontent.com/13907836/37570577-b7b723e6-2aae-11e8-85bf-b1f8b3e8799e.png)

Then use the command `catkin_create_qt_pkg <package name>` to create the QT Package.
![screenshot from 2018-03-18 13-20-17](https://user-images.githubusercontent.com/13907836/37570617-1ef3f41c-2aaf-11e8-99f2-3701d7d3b258.png)
![screenshot from 2018-03-18 13-24-45](https://user-images.githubusercontent.com/13907836/37570665-c06d87ea-2aaf-11e8-833c-6e06c74cf250.png)
After Package Creation do a catkin clean & catkin build
* NOTE IF YOUR GETTING AN ERROR SIMILAR TO THIS : _invalid email "Lauro Cabral@gmail.com" for person "Lauro Cabral"_ , the go to the package's XML and edit the line that has  _<maintainer email="Lauro Cabral @gmail.com">Lauro Cabral</maintainer>_ and put a valid email address 
