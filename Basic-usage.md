## Running Voxblox++

The simplest way to get **Voxblox++** running is trying it out on one of the two RGB-D sequences provided here.
Start by launching the frame-wise RGB-D segmentation and the voxblox++ mapping nodes:
```bash
roslaunch gsm_node semantic_instance_segmentation_and_mapping.launch
```

### SceneNN dataset

Download the sequence 231 from the [SceneNN](http://scenenn.net/) dataset processed through [scenenn_to_rosbag](https://github.com/ethz-asl/scenenn_to_rosbag) and play the bag

```bash
roslaunch gsm_node semantic_instance_segmentation_and_mapping.launch
rosbag play 
```
Edit the path to the bag in 
