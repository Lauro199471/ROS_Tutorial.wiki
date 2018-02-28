# Overview
This in this chapter we are going to talk about motion planning, manipulation, 3D perception, kinematics, collision checking, control, and navigation using **MoveIt!** and ready-to-use navigation algorithmswhich can be used in mobile robots, especially for differential wheeled robots using **Navigation stack**.

![ros-moveit-tutorial_cover](https://user-images.githubusercontent.com/13907836/36761529-51339bec-1bd4-11e8-98a3-d41e642fb870.jpg)

MoveIt! has some good GUI to interface a new robot to MoveIt!. Also, there is a RViz plugin which enables motion planning from RViz itself. We will also see how to motion plan our robot using MoveIt! C++ APIs.Next is the Navigation stack, another set of powerful tools and libraries to work mainly for mobile robot navigation. The Navigation stack contains ready-to-use navigation algorithms which can be used in mobile robots, especially for differential wheeled robots. Using these stacks, we can make the robot autonomous and that is the final concept that we are going to
see in the Navigation stack.
# MoveIt! architecture
Let's start with MoveIt! and its architecture. Understanding the architecture of MoveIt! helps to program and interface the robot to MoveIt!. We will quickly go through the architecture and the important concepts of MoveIt!, and start interfacing and programming our robots.