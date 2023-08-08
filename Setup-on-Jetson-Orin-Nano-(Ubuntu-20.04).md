# Flashing Jetson Orin Nano
## Prerequisite
Before proceeding with the setup, ensure that you have the following:
* Jetson Orin Nano (8GB)
* Physical machine with Ubuntu 20.04 or VMWare virtual machine with Ubuntu 20.04 (minimum storage requirement: 50GB)
* Display with DP support (or prepare a DP to HDMI wire)
* Wire with DP on at least one terminal
* USB Type-C wire

**Note**: I'm unable to flash Jetson Orin Nano with WSL Ubuntu 20.04 due to a strange error (possibly because Windows and WSL are both trying to listen on the same port).

## Force Recovery
Set Jetson Orin Nano into Force Recovery mode by simply connecting `FC REC` pin with `GND` pin (these pins are right below the Jetson Orin Nano core module). This can be done with a jumper cap or simply a wire but ensure stable connection otherwise you may break the device.

![微信图片_20230427115706](https://user-images.githubusercontent.com/20547034/234755994-aab5c244-afc1-4b51-ab31-313475911541.jpg)


Then connect Jetson to your computer with USB Type-C wire and power on Jetson with DC Adapter. You should be able to see a new USB device named `APX` with `lsusb`.

## SDK
Download and install NVIDIA's SDK Manager on [SDK Manager | NVIDIA Developer](https://developer.nvidia.com/sdk-manager).

Execute `sdkmanager` in bash to start GUI interface. Then follow the instruction on [NVIDIA's document](https://docs.nvidia.com/sdk-manager/index.html).

# After Flashing
## Install ROS2 Humble
A complete guide for installing ROS2 (Humble) can be found in ROS's [documentation](http://docs.ros.org/en/humble/Installation/Alternatives/Ubuntu-Development-Setup.html). Note that trying to install ROS2 in precompiled binary version won't work for Jetson Orin Nano since it uses Ubuntu 20.04.

## Install Dependent ROS2 Packages
This project utilizes a wide range of ROS2 packages hosted on [ROS Index](https://index.ros.org/). For precompiled binary version, these packages can be installed with `rosdep`. But for source install version, you need to find their checkout URI and clone them into `src` folder inside your ROS2 workspace.

# A Quick Note on ROS2 Development
Different from conventional C++ project development. ROS2 development usually involves a ROS2 workspace folder with folder structure like this:
```
ros_ws/
├── build
├── install
├── log
└── src/
    ├── ROS_Pkg1/
    │   └── ...
    ├── ROS_Pkg2/
    │   └── ...
    └── ...
```
To build the entire project, you simply need to execute `colcon build`, it will search for `CMakeLists.txt` recursively and compile all the ROS2 packages in the workspace for you.