# [fremen](https://github.com/strands-project/fremen.git)
Source Code: https://github.com/strands-project/fremen.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [fremenserver](apt://ros-kinetic-fremenserver) | Tom Krajnik | Tom Krajnik | MIT | [`genmsg`](#package-genmsg) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`actionlib_msgs`](#package-actionlib_msgs) , [`message_runtime`](#package-message_runtime) , [`actionlib`](#package-actionlib)  |
| [frongo](apt://ros-kinetic-frongo) | Jaime Pulido Fentanes |  | MIT | [`fremenserver`](#package-fremenserver) , [`catkin`](#package-catkin) , [`mongodb_store`](#package-mongodb_store)  |
| [frongoweb](apt://ros-kinetic-frongoweb) | Marc Hanheide |  | MIT | [`catkin`](#package-catkin) , [`frongo`](#package-frongo) , [`rospy`](#package-rospy)  |

```
- git:
    local-name: fremen
    uri: https://github.com/strands-project/fremen.git
    version: master
```
# [bayes_tracking](https://github.com/LCAS/bayestracking.git)
Source Code: https://github.com/LCAS/bayestracking.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_tracking](apt://ros-kinetic-bayes-tracking) | Christian Dondrup, Marc Hanheide | Nicola Bellotto | MIT | [`catkin`](#package-catkin) , [`cv_bridge`](#package-cv_bridge)  |

```
- git:
    local-name: bayes_tracking
    uri: https://github.com/LCAS/bayestracking.git
    version: master
```
# [people_detection](https://github.com/lcas/people_detection.git)
Source Code: https://github.com/lcas/people_detection.git (branch: kinetic-devel)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [people_msgs](apt://ros-kinetic-people-msgs) | Marc Hanheide | Caroline Pantofaru | BSD | [`message_generation`](#package-message_generation) , [`catkin`](#package-catkin) , [`message_runtime`](#package-message_runtime) , [`geometry_msgs`](#package-geometry_msgs) , [`std_msgs`](#package-std_msgs)  |

```
- git:
    local-name: people_detection
    uri: https://github.com/lcas/people_detection.git
    version: kinetic-devel
```
# [mongodb_store](https://github.com/strands-project/mongodb_store.git)
Source Code: https://github.com/strands-project/mongodb_store.git (branch: kinetic-devel)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [mongodb_store_msgs](apt://ros-kinetic-mongodb-store-msgs) | Nick Hawes | Nick Hawes | MIT | [`message_generation`](#package-message_generation) , [`actionlib_msgs`](#package-actionlib_msgs) , [`message_runtime`](#package-message_runtime) , [`catkin`](#package-catkin) , [`actionlib`](#package-actionlib)  |
| [libmongocxx_ros](apt://ros-kinetic-libmongocxx-ros) | Marc Hanheide |  | Apache | [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp)  |
| [mongodb_store](apt://ros-kinetic-mongodb-store) | Chris Burbridge, Nick Hawes | Chris Burbridge, Nick Hawes | MIT | [`mongodb_store_msgs`](#package-mongodb_store_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`std_srvs`](#package-std_srvs) , [`std_msgs`](#package-std_msgs) , [`topic_tools`](#package-topic_tools) , [`rostest`](#package-rostest) , [`geometry_msgs`](#package-geometry_msgs) , [`message_generation`](#package-message_generation) , [`rospy`](#package-rospy) , [`libmongocxx_ros`](#package-libmongocxx_ros)  |

```
- git:
    local-name: mongodb_store
    uri: https://github.com/strands-project/mongodb_store.git
    version: kinetic-devel
```
# [iliad_distribution](https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git)
Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [iliad_restricted](apt://ros-kinetic-iliad-restricted) | Marc Hanheide |  | MIT | [`iliad_distribution`](#package-iliad_distribution) , [`iliad_smp`](#package-iliad_smp) , [`catkin`](#package-catkin)  |
| [iliad_distribution](apt://ros-kinetic-iliad-distribution) | Marc Hanheide |  | MIT | [`hrsi_velocity_costmaps`](#package-hrsi_velocity_costmaps) , [`frongo`](#package-frongo) , [`catkin`](#package-catkin) , [`navigation_oru`](#package-navigation_oru) , [`spencer_people_tracking_full`](#package-spencer_people_tracking_full) , [`hrsi_launch`](#package-hrsi_launch) , [`frongoweb`](#package-frongoweb)  |

```
- git:
    local-name: iliad_distribution
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git
    version: master
```
# [spencer_people_tracking](https://github.com/lcas/spencer_people_tracking.git)
Source Code: https://github.com/lcas/spencer_people_tracking.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [spencer_perception_mocks](apt://ros-kinetic-spencer-perception-mocks) | Dr. Mock |  | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`spencer_vision_msgs`](#package-spencer_vision_msgs) , [`roslib`](#package-roslib) , [`std_msgs`](#package-std_msgs) , [`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs) , [`rospy`](#package-rospy) , [`sensor_msgs`](#package-sensor_msgs) , [`geometry_msgs`](#package-geometry_msgs)  |
| [spencer_control_msgs](apt://ros-kinetic-spencer-control-msgs) | Timm Linder | Timm Linder | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_generation`](#package-message_generation) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs)  |
| [spencer_tracking_utils](apt://ros-kinetic-spencer-tracking-utils) | Timm Linder |  | BSD | [`nav_msgs`](#package-nav_msgs) , [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`roslib`](#package-roslib) , [`eigen_conversions`](#package-eigen_conversions) , [`cmake_modules`](#package-cmake_modules) , [`rospy`](#package-rospy) , [`tf`](#package-tf)  |
| [srl_tracking_exporter](apt://ros-kinetic-srl-tracking-exporter) | Timm Linder | Timm Linder | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roslib`](#package-roslib) , [`eigen_conversions`](#package-eigen_conversions) , [`message_generation`](#package-message_generation) , [`rospy`](#package-rospy) , [`tf`](#package-tf) , [`tf_conversions`](#package-tf_conversions)  |
| [spencer_people_tracking_full](apt://ros-kinetic-spencer-people-tracking-full) | Timm Linder |  | BSD | [`spencer_perception_mocks`](#package-spencer_perception_mocks) , [`spencer_control_msgs`](#package-spencer_control_msgs) , [`spencer_tracking_utils`](#package-spencer_tracking_utils) , [`rwth_ground_plane`](#package-rwth_ground_plane) , [`catkin`](#package-catkin) , [`srl_tracking_logfile_import`](#package-srl_tracking_logfile_import) , [`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs) , [`srl_tracking_exporter`](#package-srl_tracking_exporter) , [`srl_laser_segmentation`](#package-srl_laser_segmentation) , [`pcl_people_detector`](#package-pcl_people_detector) , [`spencer_leg_detector_wrapper`](#package-spencer_leg_detector_wrapper) , [`srl_laser_detectors`](#package-srl_laser_detectors) , [`spencer_tracking_metrics`](#package-spencer_tracking_metrics) , [`srl_laser_features`](#package-srl_laser_features) , [`track_annotation_tool`](#package-track_annotation_tool) , [`spencer_group_tracking`](#package-spencer_group_tracking) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`video_to_bagfile`](#package-video_to_bagfile) , [`spencer_detected_person_conversion`](#package-spencer_detected_person_conversion) , [`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs) , [`spencer_tracking_rviz_plugin`](#package-spencer_tracking_rviz_plugin) , [`rwth_ground_hog`](#package-rwth_ground_hog) , [`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs) , [`spencer_people_tracking_launch`](#package-spencer_people_tracking_launch) , [`srl_nearest_neighbor_tracker`](#package-srl_nearest_neighbor_tracker) , [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`spencer_social_relations`](#package-spencer_social_relations) , [`spencer_vision_msgs`](#package-spencer_vision_msgs) , [`spencer_bagfile_tools`](#package-spencer_bagfile_tools) , [`spencer_detected_person_association`](#package-spencer_detected_person_association) , [`rwth_upper_body_detector`](#package-rwth_upper_body_detector)  |
| [pcl_people_detector](apt://ros-kinetic-pcl-people-detector) | Timm Linder | Matteo Munaro, Timm Linder, Timm Linder | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`spencer_vision_msgs`](#package-spencer_vision_msgs) , [`roslib`](#package-roslib) , [`eigen_conversions`](#package-eigen_conversions) , [`cmake_modules`](#package-cmake_modules) , [`visualization_msgs`](#package-visualization_msgs) , [`pcl_conversions`](#package-pcl_conversions) , [`tf_conversions`](#package-tf_conversions)  |
| [spencer_leg_detector_wrapper](apt://ros-kinetic-spencer-leg-detector-wrapper) | Timm Linder | Timm Linder | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin)  |
| [srl_tracking_logfile_import](apt://ros-kinetic-srl-tracking-logfile-import) | Timm Linder | Timm Linder | BSD | [`tf`](#package-tf) , [`catkin`](#package-catkin) , [`roslib`](#package-roslib) , [`srl_laser_segmentation`](#package-srl_laser_segmentation) , [`rospy`](#package-rospy)  |
| [spencer_group_tracking](apt://ros-kinetic-spencer-group-tracking) | Timm Linder | Timm Linder | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`tf`](#package-tf) , [`rospy`](#package-rospy) , [`roslib`](#package-roslib) , [`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)  |
| [spencer_tracking_msgs](apt://ros-kinetic-spencer-tracking-msgs) | Timm Linder, Stefan Breuers, Lucas Beyer | Timm Linder, Stefan Breuers, Lucas Beyer | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_generation`](#package-message_generation) , [`geometry_msgs`](#package-geometry_msgs) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs)  |
| [spencer_detected_person_conversion](apt://ros-kinetic-spencer-detected-person-conversion) | Timm Linder |  | BSD | [`catkin`](#package-catkin) , [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`roslib`](#package-roslib) , [`rospy`](#package-rospy)  |
| [spencer_people_tracking_launch](apt://ros-kinetic-spencer-people-tracking-launch) | Timm Linder | Timm Linder, Stefan Breuers | BSD | [`spencer_tracking_rviz_plugin`](#package-spencer_tracking_rviz_plugin) , [`catkin`](#package-catkin) , [`roslib`](#package-roslib) , [`map_server`](#package-map_server) , [`jsk_rviz_plugins`](#package-jsk_rviz_plugins) , [`srl_nearest_neighbor_tracker`](#package-srl_nearest_neighbor_tracker) , [`openni2_launch`](#package-openni2_launch) , [`spencer_detected_person_association`](#package-spencer_detected_person_association)  |
| [rwth_ground_hog](apt://ros-kinetic-rwth-ground-hog) | Christian Dondrup | Christian Dondrup, Dennis Mitzel | GPLv3 | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_filters`](#package-message_filters) , [`roslib`](#package-roslib) , [`std_msgs`](#package-std_msgs) , [`image_transport`](#package-image_transport) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs) , [`rospy`](#package-rospy)  |
| [srl_nearest_neighbor_tracker](apt://ros-kinetic-srl-nearest-neighbor-tracker) | Timm Linder | Timm Linder, Fabian Girrbach | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roslib`](#package-roslib) , [`srl_laser_segmentation`](#package-srl_laser_segmentation) , [`eigen_conversions`](#package-eigen_conversions) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`cmake_modules`](#package-cmake_modules) , [`angles`](#package-angles) , [`tf`](#package-tf) , [`tf_conversions`](#package-tf_conversions)  |
| [spencer_social_relations](apt://ros-kinetic-spencer-social-relations) | Timm Linder |  | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`roslib`](#package-roslib) , [`eigen_conversions`](#package-eigen_conversions) , [`cmake_modules`](#package-cmake_modules) , [`rospy`](#package-rospy) , [`tf`](#package-tf) , [`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)  |
| [spencer_social_relation_msgs](apt://ros-kinetic-spencer-social-relation-msgs) | Timm Linder | Timm Linder | BSD | [`nav_msgs`](#package-nav_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`std_msgs`](#package-std_msgs) , [`message_runtime`](#package-message_runtime) , [`sensor_msgs`](#package-sensor_msgs) , [`geometry_msgs`](#package-geometry_msgs) , [`message_generation`](#package-message_generation)  |
| [spencer_tracking_rviz_plugin](apt://ros-kinetic-spencer-tracking-rviz-plugin) | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`rviz`](#package-rviz) , [`roslib`](#package-roslib) , [`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs) , [`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)  |
| [rwth_ground_plane](apt://ros-kinetic-rwth-ground-plane) | Dennis Mitzel, Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD | [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_filters`](#package-message_filters) , [`sensor_msgs`](#package-sensor_msgs) , [`roslib`](#package-roslib) , [`std_msgs`](#package-std_msgs) , [`image_transport`](#package-image_transport) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs) , [`tf`](#package-tf) , [`cv_bridge`](#package-cv_bridge)  |
| [spencer_tracking_metrics](apt://ros-kinetic-spencer-tracking-metrics) | Timm Linder | Timm Linder, Fabian Girrbach, Other authors (for actual CLEAR MOT and OSPA implementations) | For research use only (PyMot licensing is unclear) | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`message_filters`](#package-message_filters) , [`tf`](#package-tf) , [`rospy`](#package-rospy) , [`roslib`](#package-roslib) , [`sensor_msgs`](#package-sensor_msgs)  |
| [track_annotation_tool](apt://ros-kinetic-track-annotation-tool) | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`rviz`](#package-rviz) , [`rqt_gui`](#package-rqt_gui) , [`rqt_gui_py`](#package-rqt_gui_py) , [`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)  |
| [srl_laser_segmentation](apt://ros-kinetic-srl-laser-segmentation) | Timm Linder | Matthias Luber, Timm Linder | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`std_msgs`](#package-std_msgs) , [`message_runtime`](#package-message_runtime) , [`sensor_msgs`](#package-sensor_msgs) , [`eigen_conversions`](#package-eigen_conversions) , [`visualization_msgs`](#package-visualization_msgs) , [`message_generation`](#package-message_generation)  |
| [spencer_diagnostics](apt://ros-kinetic-spencer-diagnostics) | Timm Linder | Timm Linder | BSD | [`spencer_control_msgs`](#package-spencer_control_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`diagnostic_updater`](#package-diagnostic_updater) , [`tf`](#package-tf) , [`roslib`](#package-roslib) , [`diagnostic_msgs`](#package-diagnostic_msgs)  |
| [srl_laser_detectors](apt://ros-kinetic-srl-laser-detectors) | Timm Linder | Matthias Luber, Kai O. Arras, Timm Linder | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_filters`](#package-message_filters) , [`sensor_msgs`](#package-sensor_msgs) , [`message_runtime`](#package-message_runtime) , [`srl_laser_segmentation`](#package-srl_laser_segmentation) , [`eigen_conversions`](#package-eigen_conversions) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`message_generation`](#package-message_generation) , [`srl_laser_features`](#package-srl_laser_features)  |
| [srl_laser_features](apt://ros-kinetic-srl-laser-features) | Timm Linder | Kai O. Arras, Matthias Luber, Timm Linder | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`eigen_conversions`](#package-eigen_conversions)  |
| [spencer_bagfile_tools](apt://ros-kinetic-spencer-bagfile-tools) | Timm Linder |  | BSD | [`image_geometry`](#package-image_geometry) , [`dynamic_reconfigure`](#package-dynamic_reconfigure) , [`catkin`](#package-catkin) , [`sensor_msgs`](#package-sensor_msgs) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`image_transport`](#package-image_transport) , [`message_generation`](#package-message_generation) , [`rospy`](#package-rospy) , [`cv_bridge`](#package-cv_bridge) , [`nav_msgs`](#package-nav_msgs) , [`compressed_depth_image_transport`](#package-compressed_depth_image_transport) , [`roscpp`](#package-roscpp) , [`roslib`](#package-roslib) , [`camera_calibration_parsers`](#package-camera_calibration_parsers) , [`geometry_msgs`](#package-geometry_msgs) , [`compressed_image_transport`](#package-compressed_image_transport) , [`tf`](#package-tf)  |
| [video_to_bagfile](apt://ros-kinetic-video-to-bagfile) | Timm Linder |  | BSD | [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`rospy`](#package-rospy) , [`roslib`](#package-roslib) , [`cv_bridge`](#package-cv_bridge) , [`rosbag`](#package-rosbag) , [`image_transport`](#package-image_transport)  |
| [spencer_vision_msgs](apt://ros-kinetic-spencer-vision-msgs) | Lucas Beyer, Stefan Breuers, Timm Linder | Timm Linder, Stefan Breuers, Lucas Beyer | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`sensor_msgs`](#package-sensor_msgs) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`geometry_msgs`](#package-geometry_msgs) , [`message_generation`](#package-message_generation)  |
| [spencer_human_attribute_msgs](apt://ros-kinetic-spencer-human-attribute-msgs) | Timm Linder | Timm Linder | BSD | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_generation`](#package-message_generation) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs)  |
| [rwth_perception_people_msgs](apt://ros-kinetic-rwth-perception-people-msgs) | Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD | [`message_generation`](#package-message_generation) , [`catkin`](#package-catkin) , [`roslib`](#package-roslib) , [`geometry_msgs`](#package-geometry_msgs) , [`std_msgs`](#package-std_msgs)  |
| [spencer_detected_person_association](apt://ros-kinetic-spencer-detected-person-association) | Timm Linder |  | BSD | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_filters`](#package-message_filters) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`eigen_conversions`](#package-eigen_conversions) , [`cmake_modules`](#package-cmake_modules) , [`rospy`](#package-rospy) , [`message_generation`](#package-message_generation) , [`nodelet`](#package-nodelet) , [`tf_conversions`](#package-tf_conversions)  |
| [rwth_upper_body_detector](apt://ros-kinetic-rwth-upper-body-detector) | Stefan Breuers | Christian Dondrup, Dennis Mitzel | Academic/research use only | [`spencer_tracking_msgs`](#package-spencer_tracking_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`sensor_msgs`](#package-sensor_msgs) , [`roslib`](#package-roslib) , [`std_msgs`](#package-std_msgs) , [`image_transport`](#package-image_transport) , [`spencer_diagnostics`](#package-spencer_diagnostics) , [`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs) , [`geometry_msgs`](#package-geometry_msgs) , [`cv_bridge`](#package-cv_bridge)  |

```
- git:
    local-name: spencer_people_tracking
    uri: https://github.com/lcas/spencer_people_tracking.git
    version: master
```
# [strands_perception_people](https://github.com/strands-project/strands_perception_people.git)
Source Code: https://github.com/strands-project/strands_perception_people.git (branch: kinetic-devel)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_people_tracker](apt://ros-kinetic-bayes-people-tracker) | Marc Hanheide | Christian Dondrup | MIT | [`bayes_tracking`](#package-bayes_tracking) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`tf`](#package-tf) , [`geometry_msgs`](#package-geometry_msgs) , [`people_msgs`](#package-people_msgs) , [`visualization_msgs`](#package-visualization_msgs) , [`message_generation`](#package-message_generation) , [`rosbag_migration_rule`](#package-rosbag_migration_rule)  |

```
- git:
    local-name: strands_perception_people
    uri: https://github.com/strands-project/strands_perception_people.git
    version: kinetic-devel
```
# [strands_qsr_lib](https://github.com/strands-project/strands_qsr_lib.git)
Source Code: https://github.com/strands-project/strands_qsr_lib.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [qsr_lib](apt://ros-kinetic-qsr-lib) | Yiannis Gatsoulis, Marc Hanheide |  | MIT | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`rostest`](#package-rostest) , [`rospy`](#package-rospy) , [`rosunit`](#package-rosunit) , [`message_generation`](#package-message_generation)  |
| [qsr_prob_rep](apt://ros-kinetic-qsr-prob-rep) | Marc Hanheide | Christian Dondrup | GPLv2 | [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`rostest`](#package-rostest) , [`rospy`](#package-rospy) , [`rosunit`](#package-rosunit) , [`message_generation`](#package-message_generation) , [`std_srvs`](#package-std_srvs)  |

```
- git:
    local-name: strands_qsr_lib
    uri: https://github.com/strands-project/strands_qsr_lib.git
    version: master
```
# [oru_navigation](https://github.com/OrebroUniversity/navigation_oru-release.git)
Source Code: https://github.com/OrebroUniversity/navigation_oru-release.git (branch: master)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [orunav_constraint_extract](apt://ros-kinetic-orunav-constraint-extract) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`tf`](#package-tf)  |
| [cititruck_description](apt://ros-kinetic-cititruck-description) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |
| [orunav_params](apt://ros-kinetic-orunav-params) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |
| [orunav_msgs](apt://ros-kinetic-orunav-msgs) | Henrik Andreasson, Federico Pecora |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`message_generation`](#package-message_generation) , [`geometry_msgs`](#package-geometry_msgs) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs)  |
| [orunav_debug](apt://ros-kinetic-orunav-debug) | Henrik Andreasson |  | TODO | [`orunav_node_utils`](#package-orunav_node_utils) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`tf`](#package-tf)  |
| [orunav_motion_planner](apt://ros-kinetic-orunav-motion-planner) | Marcello Cirillo |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`visualization_msgs`](#package-visualization_msgs) , [`cv_bridge`](#package-cv_bridge)  |
| [gazebo_worlds_oru](apt://ros-kinetic-gazebo-worlds-oru) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |
| [orunav_conversions](apt://ros-kinetic-orunav-conversions) | Henrik Andreasson |  | TODO | [`tf`](#package-tf) , [`orunav_msgs`](#package-orunav_msgs) , [`catkin`](#package-catkin)  |
| [orunav_pallet_detection_sdf](apt://ros-kinetic-orunav-pallet-detection-sdf) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`cv_bridge`](#package-cv_bridge) , [`tf_conversions`](#package-tf_conversions) , [`pcl_ros`](#package-pcl_ros)  |
| [orunav_trajectory_processor](apt://ros-kinetic-orunav-trajectory-processor) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`tf`](#package-tf)  |
| [orunav_path_pool](apt://ros-kinetic-orunav-path-pool) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`visualization_msgs`](#package-visualization_msgs)  |
| [orunav_node_utils](apt://ros-kinetic-orunav-node-utils) | Henrik Andreasson |  | TODO | [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_rviz`](#package-orunav_rviz) , [`orunav_msgs`](#package-orunav_msgs)  |
| [cititruck_teleop](apt://ros-kinetic-cititruck-teleop) | Henrik Andreasson |  | TODO | [`tf`](#package-tf) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp)  |
| [orunav_geometry](apt://ros-kinetic-orunav-geometry) | Henrik Andreasson |  | TODO | [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`catkin`](#package-catkin) , [`angles`](#package-angles)  |
| [orunav_rviz](apt://ros-kinetic-orunav-rviz) | Henrik Andreasson |  | TODO | [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`catkin`](#package-catkin) , [`orunav_conversions`](#package-orunav_conversions) , [`tf`](#package-tf) , [`visualization_msgs`](#package-visualization_msgs)  |
| [navigation_oru](apt://ros-kinetic-navigation-oru) | Henrik Andreasson | Henrik Andreasson, Federico Pecora, Todor Stoyanov, Marcello Cirillo, Daniel Canelhas, Alexander Sherikov, Dimitar Dimitrov | TODO | [`orunav_constraint_extract`](#package-orunav_constraint_extract) , [`map_server`](#package-map_server) , [`orunav_msgs`](#package-orunav_msgs) , [`catkin`](#package-catkin) , [`orunav_params`](#package-orunav_params) , [`orunav_trajectory_processor`](#package-orunav_trajectory_processor) , [`cititruck_teleop`](#package-cititruck_teleop) , [`orunav_geometry`](#package-orunav_geometry) , [`gazebo_plugins_oru`](#package-gazebo_plugins_oru) , [`orunav_rviz`](#package-orunav_rviz) , [`orunav_rosbag_tools`](#package-orunav_rosbag_tools) , [`orunav_motion_planner`](#package-orunav_motion_planner) , [`orunav_path_pool`](#package-orunav_path_pool) , [`cititruck_description`](#package-cititruck_description) , [`gazebo_models_oru`](#package-gazebo_models_oru) , [`orunav_mpc`](#package-orunav_mpc) , [`orunav_node_utils`](#package-orunav_node_utils) , [`orunav_pallet_detection_sdf`](#package-orunav_pallet_detection_sdf) , [`orunav_launch`](#package-orunav_launch) , [`gazebo_worlds_oru`](#package-gazebo_worlds_oru) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_debug`](#package-orunav_debug) , [`orunav_path_smoother`](#package-orunav_path_smoother) , [`euro_pallet`](#package-euro_pallet) , [`orunav_coordinator_fake`](#package-orunav_coordinator_fake) , [`orunav_generic`](#package-orunav_generic) , [`orunav_vehicle_execution`](#package-orunav_vehicle_execution) , [`orunav_fork_control`](#package-orunav_fork_control) , [`cititruck_gazebo`](#package-cititruck_gazebo)  |
| [orunav_rosbag_tools](apt://ros-kinetic-orunav-rosbag-tools) | han |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`rosconsole`](#package-rosconsole) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`eigen_conversions`](#package-eigen_conversions) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`tf`](#package-tf) , [`pcl_conversions`](#package-pcl_conversions) , [`rosbag`](#package-rosbag) , [`tf_conversions`](#package-tf_conversions) , [`pcl_ros`](#package-pcl_ros)  |
| [orunav_mpc](apt://ros-kinetic-orunav-mpc) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`sensor_msgs`](#package-sensor_msgs) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`tf`](#package-tf)  |
| [gazebo_models_oru](apt://ros-kinetic-gazebo-models-oru) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |
| [gazebo_plugins_oru](apt://ros-kinetic-gazebo-plugins-oru) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`rospy`](#package-rospy) , [`roscpp`](#package-roscpp)  |
| [orunav_launch](apt://ros-kinetic-orunav-launch) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |
| [euro_pallet](apt://ros-kinetic-euro-pallet) | Henrik Andreasson |  | TODO | [`visualization_msgs`](#package-visualization_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`resource_retriever`](#package-resource_retriever)  |
| [orunav_path_smoother](apt://ros-kinetic-orunav-path-smoother) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`orunav_constraint_extract`](#package-orunav_constraint_extract) , [`orunav_trajectory_processor`](#package-orunav_trajectory_processor) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`acado`](#package-acado)  |
| [orunav_coordinator_fake](apt://ros-kinetic-orunav-coordinator-fake) | Henrik Andreasson |  | TODO | [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`visualization_msgs`](#package-visualization_msgs)  |
| [orunav_generic](apt://ros-kinetic-orunav-generic) | Henrik Andreasson |  | TODO | [`cmake_modules`](#package-cmake_modules) , [`catkin`](#package-catkin) , [`angles`](#package-angles)  |
| [orunav_vehicle_execution](apt://ros-kinetic-orunav-vehicle-execution) | Henrik Andreasson, Federico Pecora |  | TODO | [`orunav_constraint_extract`](#package-orunav_constraint_extract) , [`orunav_trajectory_processor`](#package-orunav_trajectory_processor) , [`catkin`](#package-catkin) , [`sensor_msgs`](#package-sensor_msgs) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`orunav_geometry`](#package-orunav_geometry) , [`cmake_modules`](#package-cmake_modules) , [`orunav_rviz`](#package-orunav_rviz) , [`nav_msgs`](#package-nav_msgs) , [`orunav_node_utils`](#package-orunav_node_utils) , [`laser_geometry`](#package-laser_geometry) , [`std_srvs`](#package-std_srvs) , [`roscpp`](#package-roscpp) , [`orunav_conversions`](#package-orunav_conversions) , [`orunav_generic`](#package-orunav_generic) , [`tf`](#package-tf)  |
| [orunav_fork_control](apt://ros-kinetic-orunav-fork-control) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin) , [`roscpp`](#package-roscpp) , [`orunav_msgs`](#package-orunav_msgs) , [`std_msgs`](#package-std_msgs) , [`cmake_modules`](#package-cmake_modules) , [`orunav_generic`](#package-orunav_generic) , [`orunav_rviz`](#package-orunav_rviz) , [`visualization_msgs`](#package-visualization_msgs)  |
| [cititruck_gazebo](apt://ros-kinetic-cititruck-gazebo) | Henrik Andreasson |  | TODO | [`catkin`](#package-catkin)  |

```
- git:
    local-name: oru_navigation
    uri: https://github.com/OrebroUniversity/navigation_oru-release.git
    version: master
```
# [strands_hri](https://github.com/strands-project/strands_hri.git)
Source Code: https://github.com/strands-project/strands_hri.git (branch: kinetic-devel)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [hrsi_state_prediction](apt://ros-kinetic-hrsi-state-prediction) | Christian Dondrup | Christian Dondrup | MIT | [`catkin`](#package-catkin) , [`hrsi_representation`](#package-hrsi_representation) , [`message_generation`](#package-message_generation) , [`rospy`](#package-rospy) , [`message_runtime`](#package-message_runtime) , [`std_msgs`](#package-std_msgs) , [`qsr_prob_rep`](#package-qsr_prob_rep)  |
| [hrsi_velocity_costmaps](apt://ros-kinetic-hrsi-velocity-costmaps) | Christian Dondrup | Christian Dondrup | MIT | [`dynamic_reconfigure`](#package-dynamic_reconfigure) , [`nav_msgs`](#package-nav_msgs) , [`catkin`](#package-catkin) , [`message_filters`](#package-message_filters) , [`bayes_people_tracker`](#package-bayes_people_tracker) , [`hrsi_state_prediction`](#package-hrsi_state_prediction) , [`rospy`](#package-rospy) , [`hrsi_representation`](#package-hrsi_representation) , [`geometry_msgs`](#package-geometry_msgs)  |
| [hrsi_launch](apt://ros-kinetic-hrsi-launch) | Christian Dondrup | Christian Dondrup | MIT | [`hrsi_state_prediction`](#package-hrsi_state_prediction) , [`catkin`](#package-catkin) , [`hrsi_representation`](#package-hrsi_representation) , [`qsr_lib`](#package-qsr_lib) , [`qsr_prob_rep`](#package-qsr_prob_rep) , [`hrsi_velocity_costmaps`](#package-hrsi_velocity_costmaps)  |
| [hrsi_representation](apt://ros-kinetic-hrsi-representation) | Christian Dondrup | Christian Dondrup | MIT | [`dynamic_reconfigure`](#package-dynamic_reconfigure) , [`nav_msgs`](#package-nav_msgs) , [`roslib`](#package-roslib) , [`catkin`](#package-catkin) , [`qsr_lib`](#package-qsr_lib) , [`std_msgs`](#package-std_msgs) , [`bayes_people_tracker`](#package-bayes_people_tracker) , [`sensor_msgs`](#package-sensor_msgs) , [`rostest`](#package-rostest) , [`geometry_msgs`](#package-geometry_msgs) , [`rosunit`](#package-rosunit) , [`rospy`](#package-rospy)  |

```
- git:
    local-name: strands_hri
    uri: https://github.com/strands-project/strands_hri.git
    version: kinetic-devel
```
# [acado](https://github.com/LCAS/acado.git)
Source Code: https://github.com/LCAS/acado.git (branch: stable)

| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [acado](apt://ros-kinetic-acado) | Marc Hanheide |  | LGPLv3 | [`catkin`](#package-catkin)  |

```
- git:
    local-name: acado
    uri: https://github.com/LCAS/acado.git
    version: stable
```

