## Datasets:
This page provides datasets collected on-board the RadMapper Robot during the experiments performed and submitted for publication in the article:

"_Distributed Radiation Field Estimation and Informative Path Planning for Nuclear Environment Characterization_".

Download the experiment dataset by following this [link](https://drive.google.com/drive/folders/13X-jI5V2ogBcyzvF-z6oypGja7fG2DNt?usp=sharing).

Download the ground truth dataset by following this [link](https://drive.google.com/drive/folders/1yF1L8DOs0-Y43IQRkJY5tGvG-M9QcGRM?usp=sharing).

Both directories contain .rviz files which are configured to display the relevant topics from the bags in the ROS visualization application, rviz. 

These datasets contain radiation measurements from the array of scintillator detectors, LiDAR point clouds, odometry from the LOAM solution, point clouds from the depth camera, terrain traversability output from the environmental mapping package, as well as the outputs of the algorithms described in the paper. The experiment dataset was collected during the workshop experiment described in the paper, while the ground truth dataset was obtained by manually commanding the rover to every grid cell location and collecting 45 or more measurements. 

A list of published topics and their brief description is provided below:
     ** /aft_mapped_to_init **
       (nav_msgs/Odometry)
       Odometry from the LOAM solution. 

     ** /elevation_mapping/elevation_map_filtered **
       (grid_map_msgs/GridMap)
       Output grid mapping

     ** /rad/controller_status **
       (visualization_msgs/Marker)
       Text marker that indicates the current state of the rover controller.

     ** /rad/count_markers **
       (visualization_msgs/Marker)
       Text marker that indicates the current counts being received at each scintillator. 

     ** /rad/cur_cells **
       (visualization_msgs/MarkerArray)
       Graphical marker that shows the current state of the curiosity grid. 

     ** /rad/grad_grid_cells **
       (visualization_msgs/MarkerArray)
       Graphical marker that indicates the current state of the believed gradient grid. In the ground truth bag, this is the measured gradient grid.

     ** /rad/gradient_markers **
       (visualization_msgs/Marker)
       Graphical marker that indicates the current gradient direction.  

     ** /rad/known_cells **
       (visualization_msgs/MarkerArray)
       Graphical marker that indicates the current number of counts at each grid cell. 

     ** /rad/mean_grid_cells **
       (visualization_msgs/MarkerArray)
       Graphical marker that indicates the current state of the believed mean grid. In the ground truth bags, this is the measured mean grid.  

     ** /rad/move_target **
       (geometry_msgs/PoseStamped)
       Position of the intermediate waypoint given to the low level controller by the local path planner. 

     ** /rad/path_lines **
       (visualization_msgs/Marker)
       Graphical marker that shows the paths sampled by the local path planner. 

     ** /rad/path_map **
       (grid_map_msgs/GridMap)
       GridMap marker that shows the traversability map used by the local path planner. 

     ** /rad/rad_curiosity_waypoint ** 
       (visualization_msgs/Marker)
       Graphical marker that indicates the current radiation curiosity waypoint. 

     ** /rad/raw_grids **
       (std_msgs/Float64MultiArray)
       Raw data message that contains the current state of all grids used by the distributed radiation mapping algorithm. 

     ** /rad/roverPos ** 
       (geometry_msgs/PoseStamped)
       Position message which tracks the centroid of the scintillator positions.  

     ** /rad/sensor_1/counts **
       (std_msgs/UInt32)
       Data message with the counts measured on Scintillator 1 over 100mSec period.

     ** /rad/sensor_2/counts **
       (std_msgs/UInt32)
       Data message with the counts measured on Scintillator 2 over 100mSec period.

     ** /rad/sensor_3/counts **
       (std_msgs/UInt32)
       Data message with the counts measured on Scintillator 3 over 100mSec period. 

     ** /rad/unc_mean_grid_cells **
       (visualization_msgs/MarkerArray)
       Graphical marker that indicates the current state of the intensity uncertainty grid. 

     ** /rad/unc_grad_grid_cells ** 
       (visualization_msgs/MarkerArray)
       Graphical marker that indicates the current state of the gradient uncertainty grid. 

     ** /rad/waypoint_reached ** 
       (std_msgs/Empty)
       Event message which the local path planner uses to know it has arrived at the current waypoint. 

     ** /rad/wheel_speeds ** 
       (std_msgs/Int32MultiArray)
       Wheel speed commands sent to motor controller by the low-level controller. 

     ** /tf **
       (tf2_msgs/TFMessage)
       TF messages containing transform updates. 

     ** /tf_static **
       (tf2_msgs/TFMessage)
       TF message containing the static transformations used. 

     ** /velodyne_points **
       (sensor_msgs/PointCloud2)
       Raw pointclouds from the LiDAR sensor. 

