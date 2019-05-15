```bash
sudo apt-get update
sudo apt-get install -y python-wstool python-rosdep
. /opt/ros/${ROS_DISTRO}/setup.sh
```
```bash
# Create a new voxblox_gsm workspace in 'catkin_ws'.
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
catkin config -a --cmake-args -DCMAKE_BUILD_TYPE=Release
```
Build the gsm_node
```bash
catkin build gsm_node --cmake-args -DCMAKE_BUILD_TYPE=Release

```