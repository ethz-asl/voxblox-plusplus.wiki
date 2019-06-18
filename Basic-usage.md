## Running Voxblox++

The simplest way to get **Voxblox++** running is trying it out on either one of the two RGB-D sequences listed [here](https://github.com/ethz-asl/voxblox-plusplus/wiki/Sample-Datasets).

### SceneNN dataset
After downloading the sequence 231 from the [SceneNN](http://scenenn.net/) dataset processed through [scenenn_to_rosbag](https://github.com/ethz-asl/scenenn_to_rosbag) from [here](https://github.com/ethz-asl/voxblox-plusplus/wiki/Sample-Datasets), just run:

```bash
roslaunch gsm_node scenenn_dataset.launch bag_file:=/path/to/scenenn_231.bag
```

### ASL office floor dataset
After downloading the ASL office floor dataset from [here](https://github.com/ethz-asl/voxblox-plusplus/wiki/Sample-Datasets), just run:
```bash
roslaunch gsm_node asl_office_floor_dataset.launch bag_file:=/path/to/asl_office_floor.bag
```
