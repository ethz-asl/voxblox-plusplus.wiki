## Services

**get_map:** Returns the reconstructed 3D object-level map as 3D pointcloud and the `voxel_size` needed to decode the map. Each point in the cloud represents the center of an observed voxel in the map and contains the following fields: XYZ, TSDF distance, TSDF weight, segment label and a semantic class (if any). By setting the `publish_scene_map` param to true, the pointcloud is also published on the `/gsm_node/map` topic.


