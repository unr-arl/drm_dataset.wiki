## Datasets:
This page provides datasets collected on-board the RadMapper Robot during the experiments performed and published in:

"_Distributed Radiation Field Estimation and Informative Path Planning for Nuclear Environment Characterization_".

Download the experiment dataset by following this [link](https://drive.google.com/drive/folders/13X-jI5V2ogBcyzvF-z6oypGja7fG2DNt?usp=sharing).

Download the ground truth dataset by following this [link](https://drive.google.com/drive/folders/1yF1L8DOs0-Y43IQRkJY5tGvG-M9QcGRM?usp=sharing).

Both directories contain .rviz files which are configured to display the relevant topics from the bags in the ROS visualization application, rviz. 

These datasets contain radiation measurements from the array of scintillator detectors, LiDAR point clouds(both raw and registered), odometry from the LOAM solution, point clouds from the depth camera, terrain traversability output from the environmental mapping package, as well as the outputs of the algorithms described in the paper. The experiment dataset was collected during the workshop experiment described in the paper, while the ground truth dataset was obtained by manually commanding the rover to every grid cell location and collecting 45 or more measurements. 

A list of rosbag published topics and their brief description is provided below:

