## Installing voxblox_gsm on Ubuntu 16.04 or 18.04

Create a new voxblox_gsm workspace in 'catkin_ws'
```bash
mkdir catkin_ws
cd catkin_ws
wstool init src
```
Merge the voxblox_gsm dependencies.rosinstall file and fetch code for dependencies.
```bash
wstool merge -t src https://github.com/ethz-asl/voxblox_gsm/blob/master/dependencies.rosinstall
wstool update -t src
```
Clone voxblox_gsm repository and relative submodules
```bash
cd src
git clone --recurse-submodules git@github.com:ethz-asl/voxblox_gsm.git
```
Build the gsm_node (requires c++14)
```bash
catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=14
catkin build gsm_node

```