+++
title = "Mocktail Making Robot"
date = 2026-12-10
summary = "7-DOF Franka arm pours a 'mocktail' after user places an order"
main_image = "/pouring_gif.gif"
image_position = "lower"
categories = []  # optional
tags = ["ROS 2", "RealSense", "MoveIt 2"]  # optional
github = "https://github.com/ME495-EmbeddedSystems/F26_hw3_Group1/tree/main/final_project/motion/motion"

[params]
  project_url = "/projects/mocktail-making-robot/"  # optional, external link
  featured = true  # Show in featured section on homepage
  weight = 1  # Order in featured section (lower = first)
  showInPostList = true  # Show in timeline lists alongside blog posts
+++

## Demo

The video shows the Franka arm making a "citrus fizz" drink (Sprite, grapefruit juice, and orange juice) and then mixing it.

{{< youtube z2Kwc_0eRWs >}}

## Project Overview

For the final project of ME 450: Embedded Systems in Robotics, our group enabled a Franka FER arm to pour a "mocktail" drink from a preset menu using computer vision. My primary contribution was to the control of the Franka arm to pick up and pour each bottle, along with mixing a drink. 

**Group Members:** Karissa Barbu, Gina Jiang, Marika Ragnartz, Jeremiah Richard

## System Architecture

The project can be broken down into the following major components:

- Camera Calibration - Maps camera coordinates in meters into the Franka base frame
- Computer Vision - Utilizes ultralytics YOLO package to identify the bottles and cup
- **Pour Functionality** - Controls the Franka arm to pick up and pour each bottle
- Motion Planning Interface - Simplifies path planning and execution by using a custom Python library to wrap the MoveIt 2 framework

{{< figure src="/mocktail_block_diagram.jpg" caption="Block Diagram" >}}

## Primary Contribution: Pouring and Mixing
### Pouring

The main control node (pour_node) receives the positions of the bottles and the cup from computer vision and determines the path to take to execute the drink order.

{{< figure src="/pouring.gif" caption="Pouring a bottle" width="300px" >}}

1. Planning a Path Before Pouring

After picking up a bottle, the robot plans two paths and picks the shortest path to move to the pouring position. There is a constraint to keep the gripper orientation parallel to the ground when grasping a bottle and moving into the pour position. 

2. Pouring 

The pour position is determined relative to the cup position. It has a position constraint and an orientation constraint to ensure that the gripper rotates in the correct direction to pour the bottle. When finishing the pour, the robot arm moves slightly backward to reduce the amount of liquid spilled.

3. Placing the Bottle Back Down

After pouring, the robot reverses the trajectory of the path it took and places the bottle down in the same location it picked the bottle up from.

### Mixing

After successfully pouring a drink from the menu, the robot can pick up a handheld, battery-powered mixer to mix the drink.

{{< figure src="/mixing-2x.gif" caption="Mixing a drink (speed 2x)" width="300px" >}}
