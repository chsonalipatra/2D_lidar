# YDLIDAR X2 setup for ROS Melodic

Step-by-step commands for getting a YDLIDAR X2 2D lidar running with ROS Melodic and viewing its scans in RViz.

The full manual is [YDLIDAR_X2_ROS-SETUP-USER_MANUAL.odt](YDLIDAR_X2_ROS-SETUP-USER_MANUAL.odt).

## Summary

1. Create a workspace and clone the driver and SDK:

   ```bash
   mkdir -p ~/ydlidar_ws/src
   cd ~/ydlidar_ws/src
   git clone https://github.com/YDLIDAR/ydlidar_ros_driver.git
   cd ydlidar_ros_driver
   git clone https://github.com/YDLIDAR/YDLidar-SDK.git
   ```

2. Build and install the SDK:

   ```bash
   cd ~/ydlidar_ws/src/ydlidar_ros_driver/YDLidar-SDK
   mkdir build && cd build
   cmake ..
   make
   sudo make install
   ```

3. Build the driver and load the workspace:

   ```bash
   cd ~/ydlidar_ws
   catkin_make
   source devel/setup.bash
   ```

4. Set up the serial port rules:

   ```bash
   chmod 0777 src/ydlidar_ros_driver/startup/*
   sudo sh src/ydlidar_ros_driver/startup/initenv.sh
   ```

5. Reconnect the lidar, check that it appears, and launch it:

   ```bash
   ls /dev/ | grep USB
   roslaunch ydlidar_ros_driver X2.launch
   ```

6. Run `rviz` in another terminal to view the scan.

The manual also covers editing `X2.launch` and `lidar_view.launch`.
