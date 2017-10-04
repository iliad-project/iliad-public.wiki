This is an overview of repositories and packages that form part of the `iliad_distribution` distribution. Included are all repositories and packages that `iliad_distribution` depends on and are hosted under one of the following organisations:
* [lcas](https://github.com/lcas)
* [iliad](https://gitsvn-nt.oru.se/iliad)
* [strands-project](https://github.com/strands-project)
* [orebrouniversity](https://github.com/OrebroUniversity)

_This page is auto-generated for ROS distribution `kinetic`._


# Cloning all repositories
Copy the following code block into the file `.rosinstall` in your `src/` directory of your workspace and run `wstool up` to pull in all sources at once. An easy way to do it is `cat >> .rosinstall` and pasting the block below, followed by `[Ctrl-D]`, and then runnning `wstool up`. In order to the install all dependencies required to compile the code, simply do this in your source dir:
1. `rosdep update`
2. `rosdep install -i --from-paths .`


```
- git:
    local-name: fremen
    uri: https://github.com/strands-project/fremen.git
    version: master
- git:
    local-name: bayes_tracking
    uri: https://github.com/LCAS/bayestracking.git
    version: master
- git:
    local-name: people_detection
    uri: https://github.com/lcas/people_detection.git
    version: kinetic-devel
- git:
    local-name: mongodb_store
    uri: https://github.com/strands-project/mongodb_store.git
    version: kinetic-devel
- git:
    local-name: iliad_distribution
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git
    version: master
- git:
    local-name: spencer_people_tracking
    uri: https://github.com/lcas/spencer_people_tracking.git
    version: master
- git:
    local-name: strands_perception_people
    uri: https://github.com/strands-project/strands_perception_people.git
    version: kinetic-devel
- git:
    local-name: strands_qsr_lib
    uri: https://github.com/strands-project/strands_qsr_lib.git
    version: master
- git:
    local-name: oru_navigation
    uri: https://github.com/OrebroUniversity/navigation_oru-release.git
    version: master
- git:
    local-name: strands_hri
    uri: https://github.com/strands-project/strands_hri.git
    version: kinetic-devel
- git:
    local-name: acado
    uri: https://github.com/LCAS/acado.git
    version: stable

```

---

# [fremen](https://github.com/strands-project/fremen.git)
Source Code: https://github.com/strands-project/fremen.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: fremen
    uri: https://github.com/strands-project/fremen.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [fremenserver](apt://ros-kinetic-fremenserver) | Tom Krajnik | Tom Krajnik | MIT | [`genmsg`](#) , [`catkin`](#) , [`roscpp`](#) , [`actionlib_msgs`](#) , [`message_runtime`](#) , [`actionlib`](#)  |
| [frongo](apt://ros-kinetic-frongo) | Jaime Pulido Fentanes |  | MIT | [`fremenserver`](#fremen) , [`catkin`](#) , [`mongodb_store`](#mongodb_store)  |
| [frongoweb](apt://ros-kinetic-frongoweb) | Marc Hanheide |  | MIT | [`catkin`](#) , [`frongo`](#fremen) , [`rospy`](#)  |
---

# [bayes_tracking](https://github.com/LCAS/bayestracking.git)
Source Code: https://github.com/LCAS/bayestracking.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: bayes_tracking
    uri: https://github.com/LCAS/bayestracking.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_tracking](apt://ros-kinetic-bayes-tracking) | Christian Dondrup, Marc Hanheide | Nicola Bellotto | MIT | [`catkin`](#) , [`cv_bridge`](#)  |
---

# [people_detection](https://github.com/lcas/people_detection.git)
Source Code: https://github.com/lcas/people_detection.git (branch: kinetic-devel)


__`rosinstall` definition:__

```
- git:
    local-name: people_detection
    uri: https://github.com/lcas/people_detection.git
    version: kinetic-devel
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [people_msgs](apt://ros-kinetic-people-msgs) | Marc Hanheide | Caroline Pantofaru | BSD | [`message_generation`](#) , [`catkin`](#) , [`message_runtime`](#) , [`geometry_msgs`](#) , [`std_msgs`](#)  |
---

# [mongodb_store](https://github.com/strands-project/mongodb_store.git)
Source Code: https://github.com/strands-project/mongodb_store.git (branch: kinetic-devel)


__`rosinstall` definition:__

```
- git:
    local-name: mongodb_store
    uri: https://github.com/strands-project/mongodb_store.git
    version: kinetic-devel
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [mongodb_store_msgs](apt://ros-kinetic-mongodb-store-msgs) | Nick Hawes | Nick Hawes | MIT | [`message_generation`](#) , [`actionlib_msgs`](#) , [`message_runtime`](#) , [`catkin`](#) , [`actionlib`](#)  |
| [libmongocxx_ros](apt://ros-kinetic-libmongocxx-ros) | Marc Hanheide |  | Apache | [`catkin`](#) , [`roscpp`](#)  |
| [mongodb_store](apt://ros-kinetic-mongodb-store) | Chris Burbridge, Nick Hawes | Chris Burbridge, Nick Hawes | MIT | [`mongodb_store_msgs`](#mongodb_store) , [`catkin`](#) , [`roscpp`](#) , [`std_srvs`](#) , [`std_msgs`](#) , [`topic_tools`](#) , [`rostest`](#) , [`geometry_msgs`](#) , [`message_generation`](#) , [`rospy`](#) , [`libmongocxx_ros`](#mongodb_store)  |
---

# [iliad_distribution](https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git)
Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_distribution
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [iliad_distribution](apt://ros-kinetic-iliad-distribution) | Marc Hanheide |  | MIT | [`hrsi_velocity_costmaps`](#strands_hri) , [`frongo`](#fremen) , [`catkin`](#) , [`navigation_oru`](#oru_navigation) , [`spencer_people_tracking_full`](#spencer_people_tracking) , [`hrsi_launch`](#strands_hri) , [`frongoweb`](#fremen)  |
---

# [spencer_people_tracking](https://github.com/lcas/spencer_people_tracking.git)
Source Code: https://github.com/lcas/spencer_people_tracking.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: spencer_people_tracking
    uri: https://github.com/lcas/spencer_people_tracking.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [spencer_perception_mocks](apt://ros-kinetic-spencer-perception-mocks) | Dr. Mock |  | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`spencer_vision_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`std_msgs`](#) , [`spencer_human_attribute_msgs`](#spencer_people_tracking) , [`rospy`](#) , [`sensor_msgs`](#) , [`geometry_msgs`](#)  |
| [spencer_control_msgs](apt://ros-kinetic-spencer-control-msgs) | Timm Linder | Timm Linder | BSD | [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_generation`](#) , [`message_runtime`](#) , [`std_msgs`](#)  |
| [spencer_tracking_utils](apt://ros-kinetic-spencer-tracking-utils) | Timm Linder |  | BSD | [`nav_msgs`](#) , [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`roslib`](#) , [`eigen_conversions`](#) , [`cmake_modules`](#) , [`rospy`](#) , [`tf`](#)  |
| [srl_tracking_exporter](apt://ros-kinetic-srl-tracking-exporter) | Timm Linder | Timm Linder | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roslib`](#) , [`eigen_conversions`](#) , [`message_generation`](#) , [`rospy`](#) , [`tf`](#) , [`tf_conversions`](#)  |
| [spencer_people_tracking_full](apt://ros-kinetic-spencer-people-tracking-full) | Timm Linder |  | BSD | [`spencer_perception_mocks`](#spencer_people_tracking) , [`spencer_control_msgs`](#spencer_people_tracking) , [`spencer_tracking_utils`](#spencer_people_tracking) , [`rwth_ground_plane`](#spencer_people_tracking) , [`catkin`](#) , [`srl_tracking_logfile_import`](#spencer_people_tracking) , [`spencer_social_relation_msgs`](#spencer_people_tracking) , [`srl_tracking_exporter`](#spencer_people_tracking) , [`srl_laser_segmentation`](#spencer_people_tracking) , [`pcl_people_detector`](#spencer_people_tracking) , [`spencer_leg_detector_wrapper`](#spencer_people_tracking) , [`srl_laser_detectors`](#spencer_people_tracking) , [`spencer_tracking_metrics`](#spencer_people_tracking) , [`srl_laser_features`](#spencer_people_tracking) , [`track_annotation_tool`](#spencer_people_tracking) , [`spencer_group_tracking`](#spencer_people_tracking) , [`spencer_diagnostics`](#spencer_people_tracking) , [`video_to_bagfile`](#spencer_people_tracking) , [`spencer_detected_person_conversion`](#spencer_people_tracking) , [`rwth_perception_people_msgs`](#spencer_people_tracking) , [`spencer_tracking_rviz_plugin`](#spencer_people_tracking) , [`rwth_ground_hog`](#spencer_people_tracking) , [`spencer_human_attribute_msgs`](#spencer_people_tracking) , [`spencer_people_tracking_launch`](#spencer_people_tracking) , [`srl_nearest_neighbor_tracker`](#spencer_people_tracking) , [`spencer_tracking_msgs`](#spencer_people_tracking) , [`spencer_social_relations`](#spencer_people_tracking) , [`spencer_vision_msgs`](#spencer_people_tracking) , [`spencer_bagfile_tools`](#spencer_people_tracking) , [`spencer_detected_person_association`](#spencer_people_tracking) , [`rwth_upper_body_detector`](#spencer_people_tracking)  |
| [pcl_people_detector](apt://ros-kinetic-pcl-people-detector) | Timm Linder | Matteo Munaro, Timm Linder, Timm Linder | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`spencer_vision_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`eigen_conversions`](#) , [`cmake_modules`](#) , [`visualization_msgs`](#) , [`pcl_conversions`](#) , [`tf_conversions`](#)  |
| [spencer_leg_detector_wrapper](apt://ros-kinetic-spencer-leg-detector-wrapper) | Timm Linder | Timm Linder | BSD | [`roslib`](#) , [`catkin`](#)  |
| [srl_tracking_logfile_import](apt://ros-kinetic-srl-tracking-logfile-import) | Timm Linder | Timm Linder | BSD | [`tf`](#) , [`catkin`](#) , [`roslib`](#) , [`srl_laser_segmentation`](#spencer_people_tracking) , [`rospy`](#)  |
| [spencer_group_tracking](apt://ros-kinetic-spencer-group-tracking) | Timm Linder | Timm Linder | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`tf`](#) , [`rospy`](#) , [`roslib`](#) , [`spencer_social_relation_msgs`](#spencer_people_tracking)  |
| [spencer_tracking_msgs](apt://ros-kinetic-spencer-tracking-msgs) | Timm Linder, Stefan Breuers, Lucas Beyer | Timm Linder, Stefan Breuers, Lucas Beyer | BSD | [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_generation`](#) , [`geometry_msgs`](#) , [`message_runtime`](#) , [`std_msgs`](#)  |
| [spencer_detected_person_conversion](apt://ros-kinetic-spencer-detected-person-conversion) | Timm Linder |  | BSD | [`catkin`](#) , [`spencer_tracking_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`rospy`](#)  |
| [spencer_people_tracking_launch](apt://ros-kinetic-spencer-people-tracking-launch) | Timm Linder | Timm Linder, Stefan Breuers | BSD | [`spencer_tracking_rviz_plugin`](#spencer_people_tracking) , [`catkin`](#) , [`roslib`](#) , [`map_server`](#) , [`jsk_rviz_plugins`](#) , [`srl_nearest_neighbor_tracker`](#spencer_people_tracking) , [`openni2_launch`](#) , [`spencer_detected_person_association`](#spencer_people_tracking)  |
| [rwth_ground_hog](apt://ros-kinetic-rwth-ground-hog) | Christian Dondrup | Christian Dondrup, Dennis Mitzel | GPLv3 | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`message_filters`](#) , [`roslib`](#) , [`std_msgs`](#) , [`image_transport`](#) , [`spencer_diagnostics`](#spencer_people_tracking) , [`rwth_perception_people_msgs`](#spencer_people_tracking) , [`rospy`](#)  |
| [srl_nearest_neighbor_tracker](apt://ros-kinetic-srl-nearest-neighbor-tracker) | Timm Linder | Timm Linder, Fabian Girrbach | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roslib`](#) , [`srl_laser_segmentation`](#spencer_people_tracking) , [`eigen_conversions`](#) , [`spencer_diagnostics`](#spencer_people_tracking) , [`cmake_modules`](#) , [`angles`](#) , [`tf`](#) , [`tf_conversions`](#)  |
| [spencer_social_relations](apt://ros-kinetic-spencer-social-relations) | Timm Linder |  | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`roslib`](#) , [`eigen_conversions`](#) , [`cmake_modules`](#) , [`rospy`](#) , [`tf`](#) , [`spencer_social_relation_msgs`](#spencer_people_tracking)  |
| [spencer_social_relation_msgs](apt://ros-kinetic-spencer-social-relation-msgs) | Timm Linder | Timm Linder | BSD | [`nav_msgs`](#) , [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`std_msgs`](#) , [`message_runtime`](#) , [`sensor_msgs`](#) , [`geometry_msgs`](#) , [`message_generation`](#)  |
| [spencer_tracking_rviz_plugin](apt://ros-kinetic-spencer-tracking-rviz-plugin) | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`rviz`](#) , [`roslib`](#) , [`spencer_social_relation_msgs`](#spencer_people_tracking) , [`spencer_human_attribute_msgs`](#spencer_people_tracking)  |
| [rwth_ground_plane](apt://ros-kinetic-rwth-ground-plane) | Dennis Mitzel, Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD | [`catkin`](#) , [`roscpp`](#) , [`message_filters`](#) , [`sensor_msgs`](#) , [`roslib`](#) , [`std_msgs`](#) , [`image_transport`](#) , [`spencer_diagnostics`](#spencer_people_tracking) , [`rwth_perception_people_msgs`](#spencer_people_tracking) , [`tf`](#) , [`cv_bridge`](#)  |
| [spencer_tracking_metrics](apt://ros-kinetic-spencer-tracking-metrics) | Timm Linder | Timm Linder, Fabian Girrbach, Other authors (for actual CLEAR MOT and OSPA implementations) | For research use only (PyMot licensing is unclear) | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`message_filters`](#) , [`tf`](#) , [`rospy`](#) , [`roslib`](#) , [`sensor_msgs`](#)  |
| [track_annotation_tool](apt://ros-kinetic-track-annotation-tool) | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`catkin`](#) , [`rviz`](#) , [`rqt_gui`](#) , [`rqt_gui_py`](#) , [`spencer_human_attribute_msgs`](#spencer_people_tracking)  |
| [srl_laser_segmentation](apt://ros-kinetic-srl-laser-segmentation) | Timm Linder | Matthias Luber, Timm Linder | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`std_msgs`](#) , [`message_runtime`](#) , [`sensor_msgs`](#) , [`eigen_conversions`](#) , [`visualization_msgs`](#) , [`message_generation`](#)  |
| [spencer_diagnostics](apt://ros-kinetic-spencer-diagnostics) | Timm Linder | Timm Linder | BSD | [`spencer_control_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`diagnostic_updater`](#) , [`tf`](#) , [`roslib`](#) , [`diagnostic_msgs`](#)  |
| [srl_laser_detectors](apt://ros-kinetic-srl-laser-detectors) | Timm Linder | Matthias Luber, Kai O. Arras, Timm Linder | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_filters`](#) , [`sensor_msgs`](#) , [`message_runtime`](#) , [`srl_laser_segmentation`](#spencer_people_tracking) , [`eigen_conversions`](#) , [`spencer_diagnostics`](#spencer_people_tracking) , [`message_generation`](#) , [`srl_laser_features`](#spencer_people_tracking)  |
| [srl_laser_features](apt://ros-kinetic-srl-laser-features) | Timm Linder | Kai O. Arras, Matthias Luber, Timm Linder | BSD | [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`eigen_conversions`](#)  |
| [spencer_bagfile_tools](apt://ros-kinetic-spencer-bagfile-tools) | Timm Linder |  | BSD | [`image_geometry`](#) , [`dynamic_reconfigure`](#) , [`catkin`](#) , [`sensor_msgs`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`image_transport`](#) , [`message_generation`](#) , [`rospy`](#) , [`cv_bridge`](#) , [`nav_msgs`](#) , [`compressed_depth_image_transport`](#) , [`roscpp`](#) , [`roslib`](#) , [`camera_calibration_parsers`](#) , [`geometry_msgs`](#) , [`compressed_image_transport`](#) , [`tf`](#)  |
| [video_to_bagfile](apt://ros-kinetic-video-to-bagfile) | Timm Linder |  | BSD | [`catkin`](#) , [`roscpp`](#) , [`rospy`](#) , [`roslib`](#) , [`cv_bridge`](#) , [`rosbag`](#) , [`image_transport`](#)  |
| [spencer_vision_msgs](apt://ros-kinetic-spencer-vision-msgs) | Lucas Beyer, Stefan Breuers, Timm Linder | Timm Linder, Stefan Breuers, Lucas Beyer | BSD | [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`sensor_msgs`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`geometry_msgs`](#) , [`message_generation`](#)  |
| [spencer_human_attribute_msgs](apt://ros-kinetic-spencer-human-attribute-msgs) | Timm Linder | Timm Linder | BSD | [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_generation`](#) , [`message_runtime`](#) , [`std_msgs`](#)  |
| [rwth_perception_people_msgs](apt://ros-kinetic-rwth-perception-people-msgs) | Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD | [`message_generation`](#) , [`catkin`](#) , [`roslib`](#) , [`geometry_msgs`](#) , [`std_msgs`](#)  |
| [spencer_detected_person_association](apt://ros-kinetic-spencer-detected-person-association) | Timm Linder |  | BSD | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`roslib`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_filters`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`eigen_conversions`](#) , [`cmake_modules`](#) , [`rospy`](#) , [`message_generation`](#) , [`nodelet`](#) , [`tf_conversions`](#)  |
| [rwth_upper_body_detector](apt://ros-kinetic-rwth-upper-body-detector) | Stefan Breuers | Christian Dondrup, Dennis Mitzel | Academic/research use only | [`spencer_tracking_msgs`](#spencer_people_tracking) , [`catkin`](#) , [`roscpp`](#) , [`sensor_msgs`](#) , [`roslib`](#) , [`std_msgs`](#) , [`image_transport`](#) , [`spencer_diagnostics`](#spencer_people_tracking) , [`rwth_perception_people_msgs`](#spencer_people_tracking) , [`geometry_msgs`](#) , [`cv_bridge`](#)  |
---

# [strands_perception_people](https://github.com/strands-project/strands_perception_people.git)
Source Code: https://github.com/strands-project/strands_perception_people.git (branch: kinetic-devel)


__`rosinstall` definition:__

```
- git:
    local-name: strands_perception_people
    uri: https://github.com/strands-project/strands_perception_people.git
    version: kinetic-devel
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_people_tracker](apt://ros-kinetic-bayes-people-tracker) | Marc Hanheide | Christian Dondrup | MIT | [`bayes_tracking`](#bayes_tracking) , [`catkin`](#) , [`roscpp`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`tf`](#) , [`geometry_msgs`](#) , [`people_msgs`](#people_detection) , [`visualization_msgs`](#) , [`message_generation`](#) , [`rosbag_migration_rule`](#)  |
---

# [strands_qsr_lib](https://github.com/strands-project/strands_qsr_lib.git)
Source Code: https://github.com/strands-project/strands_qsr_lib.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: strands_qsr_lib
    uri: https://github.com/strands-project/strands_qsr_lib.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [qsr_lib](apt://ros-kinetic-qsr-lib) | Yiannis Gatsoulis, Marc Hanheide |  | MIT | [`roslib`](#) , [`catkin`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`rostest`](#) , [`rospy`](#) , [`rosunit`](#) , [`message_generation`](#)  |
| [qsr_prob_rep](apt://ros-kinetic-qsr-prob-rep) | Marc Hanheide | Christian Dondrup | GPLv2 | [`roslib`](#) , [`catkin`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`rostest`](#) , [`rospy`](#) , [`rosunit`](#) , [`message_generation`](#) , [`std_srvs`](#)  |
---

# [oru_navigation](https://github.com/OrebroUniversity/navigation_oru-release.git)
Source Code: https://github.com/OrebroUniversity/navigation_oru-release.git (branch: master)


__`rosinstall` definition:__

```
- git:
    local-name: oru_navigation
    uri: https://github.com/OrebroUniversity/navigation_oru-release.git
    version: master
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [orunav_constraint_extract](apt://ros-kinetic-orunav-constraint-extract) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`tf`](#)  |
| [cititruck_description](apt://ros-kinetic-cititruck-description) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
| [orunav_params](apt://ros-kinetic-orunav-params) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
| [orunav_msgs](apt://ros-kinetic-orunav-msgs) | Henrik Andreasson, Federico Pecora |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`message_generation`](#) , [`geometry_msgs`](#) , [`message_runtime`](#) , [`std_msgs`](#)  |
| [orunav_debug](apt://ros-kinetic-orunav-debug) | Henrik Andreasson |  | TODO | [`orunav_node_utils`](#oru_navigation) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`tf`](#)  |
| [orunav_motion_planner](apt://ros-kinetic-orunav-motion-planner) | Marcello Cirillo |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`visualization_msgs`](#) , [`cv_bridge`](#)  |
| [gazebo_worlds_oru](apt://ros-kinetic-gazebo-worlds-oru) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
| [orunav_conversions](apt://ros-kinetic-orunav-conversions) | Henrik Andreasson |  | TODO | [`tf`](#) , [`orunav_msgs`](#oru_navigation) , [`catkin`](#)  |
| [orunav_pallet_detection_sdf](apt://ros-kinetic-orunav-pallet-detection-sdf) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`cv_bridge`](#) , [`tf_conversions`](#) , [`pcl_ros`](#)  |
| [orunav_trajectory_processor](apt://ros-kinetic-orunav-trajectory-processor) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`tf`](#)  |
| [orunav_path_pool](apt://ros-kinetic-orunav-path-pool) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`visualization_msgs`](#)  |
| [orunav_node_utils](apt://ros-kinetic-orunav-node-utils) | Henrik Andreasson |  | TODO | [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`catkin`](#) , [`roscpp`](#) , [`orunav_rviz`](#oru_navigation) , [`orunav_msgs`](#oru_navigation)  |
| [cititruck_teleop](apt://ros-kinetic-cititruck-teleop) | Henrik Andreasson |  | TODO | [`tf`](#) , [`catkin`](#) , [`roscpp`](#)  |
| [orunav_geometry](apt://ros-kinetic-orunav-geometry) | Henrik Andreasson |  | TODO | [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`catkin`](#) , [`angles`](#)  |
| [orunav_rviz](apt://ros-kinetic-orunav-rviz) | Henrik Andreasson |  | TODO | [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`catkin`](#) , [`orunav_conversions`](#oru_navigation) , [`tf`](#) , [`visualization_msgs`](#)  |
| [navigation_oru](apt://ros-kinetic-navigation-oru) | Henrik Andreasson | Henrik Andreasson, Federico Pecora, Todor Stoyanov, Marcello Cirillo, Daniel Canelhas, Alexander Sherikov, Dimitar Dimitrov | TODO | [`orunav_constraint_extract`](#oru_navigation) , [`map_server`](#) , [`orunav_msgs`](#oru_navigation) , [`catkin`](#) , [`orunav_params`](#oru_navigation) , [`orunav_trajectory_processor`](#oru_navigation) , [`cititruck_teleop`](#oru_navigation) , [`orunav_geometry`](#oru_navigation) , [`gazebo_plugins_oru`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`orunav_rosbag_tools`](#oru_navigation) , [`orunav_motion_planner`](#oru_navigation) , [`orunav_path_pool`](#oru_navigation) , [`cititruck_description`](#oru_navigation) , [`gazebo_models_oru`](#oru_navigation) , [`orunav_mpc`](#oru_navigation) , [`orunav_node_utils`](#oru_navigation) , [`orunav_pallet_detection_sdf`](#oru_navigation) , [`orunav_launch`](#oru_navigation) , [`gazebo_worlds_oru`](#oru_navigation) , [`orunav_conversions`](#oru_navigation) , [`orunav_debug`](#oru_navigation) , [`orunav_path_smoother`](#oru_navigation) , [`euro_pallet`](#oru_navigation) , [`orunav_coordinator_fake`](#oru_navigation) , [`orunav_generic`](#oru_navigation) , [`orunav_vehicle_execution`](#oru_navigation) , [`orunav_fork_control`](#oru_navigation) , [`cititruck_gazebo`](#oru_navigation)  |
| [orunav_rosbag_tools](apt://ros-kinetic-orunav-rosbag-tools) | han |  | TODO | [`nav_msgs`](#) , [`rosconsole`](#) , [`catkin`](#) , [`roscpp`](#) , [`eigen_conversions`](#) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`tf`](#) , [`pcl_conversions`](#) , [`rosbag`](#) , [`tf_conversions`](#) , [`pcl_ros`](#)  |
| [orunav_mpc](apt://ros-kinetic-orunav-mpc) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`sensor_msgs`](#) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`tf`](#)  |
| [gazebo_models_oru](apt://ros-kinetic-gazebo-models-oru) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
| [gazebo_plugins_oru](apt://ros-kinetic-gazebo-plugins-oru) | Henrik Andreasson |  | TODO | [`catkin`](#) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`rospy`](#) , [`roscpp`](#)  |
| [orunav_launch](apt://ros-kinetic-orunav-launch) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
| [euro_pallet](apt://ros-kinetic-euro-pallet) | Henrik Andreasson |  | TODO | [`visualization_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`resource_retriever`](#)  |
| [orunav_path_smoother](apt://ros-kinetic-orunav-path-smoother) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`orunav_constraint_extract`](#oru_navigation) , [`orunav_trajectory_processor`](#oru_navigation) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`acado`](#acado)  |
| [orunav_coordinator_fake](apt://ros-kinetic-orunav-coordinator-fake) | Henrik Andreasson |  | TODO | [`nav_msgs`](#) , [`catkin`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`visualization_msgs`](#)  |
| [orunav_generic](apt://ros-kinetic-orunav-generic) | Henrik Andreasson |  | TODO | [`cmake_modules`](#) , [`catkin`](#) , [`angles`](#)  |
| [orunav_vehicle_execution](apt://ros-kinetic-orunav-vehicle-execution) | Henrik Andreasson, Federico Pecora |  | TODO | [`orunav_constraint_extract`](#oru_navigation) , [`orunav_trajectory_processor`](#oru_navigation) , [`catkin`](#) , [`sensor_msgs`](#) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`orunav_geometry`](#oru_navigation) , [`cmake_modules`](#) , [`orunav_rviz`](#oru_navigation) , [`nav_msgs`](#) , [`orunav_node_utils`](#oru_navigation) , [`laser_geometry`](#) , [`std_srvs`](#) , [`roscpp`](#) , [`orunav_conversions`](#oru_navigation) , [`orunav_generic`](#oru_navigation) , [`tf`](#)  |
| [orunav_fork_control](apt://ros-kinetic-orunav-fork-control) | Henrik Andreasson |  | TODO | [`catkin`](#) , [`roscpp`](#) , [`orunav_msgs`](#oru_navigation) , [`std_msgs`](#) , [`cmake_modules`](#) , [`orunav_generic`](#oru_navigation) , [`orunav_rviz`](#oru_navigation) , [`visualization_msgs`](#)  |
| [cititruck_gazebo](apt://ros-kinetic-cititruck-gazebo) | Henrik Andreasson |  | TODO | [`catkin`](#)  |
---

# [strands_hri](https://github.com/strands-project/strands_hri.git)
Source Code: https://github.com/strands-project/strands_hri.git (branch: kinetic-devel)


__`rosinstall` definition:__

```
- git:
    local-name: strands_hri
    uri: https://github.com/strands-project/strands_hri.git
    version: kinetic-devel
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [hrsi_state_prediction](apt://ros-kinetic-hrsi-state-prediction) | Christian Dondrup | Christian Dondrup | MIT | [`catkin`](#) , [`hrsi_representation`](#strands_hri) , [`message_generation`](#) , [`rospy`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`qsr_prob_rep`](#strands_qsr_lib)  |
| [hrsi_velocity_costmaps](apt://ros-kinetic-hrsi-velocity-costmaps) | Christian Dondrup | Christian Dondrup | MIT | [`dynamic_reconfigure`](#) , [`nav_msgs`](#) , [`catkin`](#) , [`message_filters`](#) , [`bayes_people_tracker`](#strands_perception_people) , [`hrsi_state_prediction`](#strands_hri) , [`rospy`](#) , [`hrsi_representation`](#strands_hri) , [`geometry_msgs`](#)  |
| [hrsi_launch](apt://ros-kinetic-hrsi-launch) | Christian Dondrup | Christian Dondrup | MIT | [`hrsi_state_prediction`](#strands_hri) , [`catkin`](#) , [`hrsi_representation`](#strands_hri) , [`qsr_lib`](#strands_qsr_lib) , [`qsr_prob_rep`](#strands_qsr_lib) , [`hrsi_velocity_costmaps`](#strands_hri)  |
| [hrsi_representation](apt://ros-kinetic-hrsi-representation) | Christian Dondrup | Christian Dondrup | MIT | [`dynamic_reconfigure`](#) , [`nav_msgs`](#) , [`roslib`](#) , [`catkin`](#) , [`qsr_lib`](#strands_qsr_lib) , [`std_msgs`](#) , [`bayes_people_tracker`](#strands_perception_people) , [`sensor_msgs`](#) , [`rostest`](#) , [`geometry_msgs`](#) , [`rosunit`](#) , [`rospy`](#)  |
---

# [acado](https://github.com/LCAS/acado.git)
Source Code: https://github.com/LCAS/acado.git (branch: stable)


__`rosinstall` definition:__

```
- git:
    local-name: acado
    uri: https://github.com/LCAS/acado.git
    version: stable
```

__included packages:__

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [acado](apt://ros-kinetic-acado) | Marc Hanheide |  | LGPLv3 | [`catkin`](#)  |

