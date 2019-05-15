# Installing voxblox_gsm on Ubuntu 16.04 or 18.04

### Prerequisites
Install ROS following the instructions at the [ROS installation page](http://wiki.ros.org/ROS/Installation). The full install (`ros-kinetic-desktop-full`, `ros-melodic-desktop-full`) are recommended. 

Make sure to source your ROS setup.bash script by following the instructions on the ROS installation page.

## Install voxblox++

Create a new [catkin](http://wiki.ros.org/catkin) workspace:
```bash
mkdir catkin_ws
cd catkin_ws
wstool init src
```
Merge the voxblox_gsm dependencies.rosinstall file and automatically fetch the code for dependencies:
```bash
wstool merge -t src https://github.com/ethz-asl/voxblox_gsm/blob/master/dependencies.rosinstall
wstool update -t src
```
Get the voxblox++ source code by cloning the `voxblox_plusplus` repository and relative submodules:
```bash
cd src
git clone --recurse-submodules git@github.com:ethz-asl/voxblox_gsm.git
```
Build the voxblox++ packages (requires c++14):
```bash
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=14
catkin build gsm_node

```