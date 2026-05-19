# ROS 2 ArUco Depth Detection with Intel RealSense

This package detects ArUco markers using an Intel RealSense depth camera in ROS 2.  
It publishes marker pose, debug image, TF frames, and RViz markers.

## Features

- Detects ArUco markers from RGB image
- Uses aligned depth image for depth measurement
- Estimates marker pose using OpenCV `solvePnP`
- Publishes:
  - `/aruco/debug_image`
  - `/aruco/pose`
  - `/aruco/poses`
  - `/aruco/marker_array`
  - `/tf`
- Supports RViz visualization
- One launch command starts the RealSense camera and ArUco node

## Tested Setup

- Ubuntu 24.04
- ROS 2 Jazzy
- Intel RealSense D435I
- OpenCV ArUco
- Python 3.12

## Dependencies

Install ROS 2 dependencies:

```bash
sudo apt update
sudo apt install ros-jazzy-realsense2-camera ros-jazzy-cv-bridge ros-jazzy-tf2-ros ros-jazzy-rviz2 ros-jazzy-rqt-image-view
