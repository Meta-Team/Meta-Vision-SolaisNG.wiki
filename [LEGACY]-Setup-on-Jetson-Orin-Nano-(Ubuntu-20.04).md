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
## Install CMake 3.25.3
```shell
wget https://github.com/Kitware/CMake/releases/download/v3.25.3/cmake-3.25.3.tar.gz
tar xvf cmake-3.25.3.tar.gz
cd cmake-3.25.3
./bootstrap --parallel=16
make -j16
sudo make install
```

**Note**: If you encounter error that `openssl` is not found, run this command:
```shell
sudo apt install libssl-dev
```

## Install Protobuf

```shell
sudo snap install protobuf --classic
```

## Install Boost
```shell
sudo apt install libboost-all-dev
```

## Install ZBar
```shell
sudo apt-get install libzbar-dev libzbar0
```
## Install {fmt}
*Note*: This section is no longer required since we've introduced CMake Package Manager.
```shell
# Clone GitHub repository
git clone https://github.com/fmtlib/fmt.git
cd fmt
# Create build folder
mkdir -p build && cd build
# CMake build
cmake  ..
# Build with make or ninja
cmake --build .
# Install compiled library
sudo make install
# or
sudo ninja install
```

## Install spdlog
*Note*: This section is no longer required since we've introduced CMake Package Manager.
```shell
git clone https://github.com/gabime/spdlog.git
cd spdlog && mkdir build && cd build
cmake .. -DSPDLOG_FMT_EXTERNAL=ON && make -j16 
sudo make install
```