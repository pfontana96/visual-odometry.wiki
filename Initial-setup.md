## Requisites
This project was developed using the Nvidia Jetson Nano Dev Kit using `Ubuntu 18.04` and `ROS Melodic`

## Set up catkin workspace
First we have to setup a catkin workspace with `Python 3`. For doing so, we need to install some tools:

```shell
sudo apt-get install python-catkin-tools python3-dev python3-numpy
```

The we can proceed to create the catkin workspace
```shell
git clone https://github.com/pfontana96/ottobot.git ~/catkin_ws
cd ~/catkin_ws
catkin_make -DPYTHON_EXECUTABLE=/usr/bin/python3
```

## cv_bridge support with Python3 and OpenCV 4.1.1 (Jetson Nano)

Download `cv_bridge` package for `noetic`. Although the Nano comes with Ubuntu 18.04(i.e. `melodic`), `noetic` is the one with support for installed OpenCv 4 (version installed by default on the Nano).

```shell
cd src
git clone -b noetic https://github.com/ros-perception/vision_opencv.git
```

Then, we need to modify line 11 in `~/catkin_ws/src/vision_opencv/cv_bridge/CMakeLists.txt` from:

`find_package(Boost REQUIRED python37)`

to 

`find_package(Boost REQUIRED python3)`

Finally we build the package

```shell
cd ~/catkin_ws
catkin_make
```
## tf2 support for Python 3

Install empy

```shell
sudo apt-get install python3-empy
```
Compile tf2 inside the catkin workspace
```shell
cd ~/catkin_ws/src
git clone -b melodic-devel https://github.com/ros/geometry2.git
cd ..
catkin_make
```

## Install `yaml-cpp` for correct parsing of camera intrinsics
Download [yaml-cpp-0.6.0](https://github.com/jbeder/yaml-cpp/releases/tag/yaml-cpp-0.6.0) release and unzip it. Then:


```
cd yaml-cpp-0.6.0
mkdir build && cd build
cmake -DCMAKE_POSITION_INDEPENDENT_CODE:BOOL=ON ..
make install
```