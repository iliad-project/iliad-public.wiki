# [fremen](https://github.com/strands-project/fremen.git)
* Source Code: https://github.com/strands-project/fremen.git
## Package **fremenserver**
*FremenServer is a tool for prediction of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.*
  * Depends on pkgs: [`genmsg`](#package-genmsg)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`actionlib_msgs`](#package-actionlib_msgs)[`message_runtime`](#package-message_runtime)[`actionlib`](#package-actionlib)
  * Maintainers: Tom Krajnik
  * Authors: Tom Krajnik
  * License: MIT
## Package **frongo**
*The frongo package*
  * Depends on pkgs: [`fremenserver`](#package-fremenserver)[`catkin`](#package-catkin)[`mongodb_store`](#package-mongodb_store)
  * Maintainers: Jaime Pulido Fentanes
  * Authors: 
  * License: MIT
## Package **frongoweb**
*The frongoweb package*
  * Depends on pkgs: [`catkin`](#package-catkin)[`frongo`](#package-frongo)[`rospy`](#package-rospy)
  * Maintainers: Marc Hanheide
  * Authors: 
  * License: MIT
# [bayes_tracking](https://github.com/LCAS/bayestracking.git)
* Source Code: https://github.com/LCAS/bayestracking.git
## Package **bayes_tracking**
*The bayestracking package uses extended or unscented Kalman filters to track movement. The constant velocity model has been designed to track the movement of people in cartesian space in particular.*
  * Depends on pkgs: [`catkin`](#package-catkin)[`cv_bridge`](#package-cv_bridge)
  * Maintainers: Christian Dondrup, Marc Hanheide
  * Authors: Nicola Bellotto
  * License: MIT
# [people_detection](https://github.com/lcas/people_detection.git)
* Source Code: https://github.com/lcas/people_detection.git
## Package **people_msgs**
*Messages used by nodes in the people stack.*
  * Depends on pkgs: [`message_generation`](#package-message_generation)[`catkin`](#package-catkin)[`message_runtime`](#package-message_runtime)[`geometry_msgs`](#package-geometry_msgs)[`std_msgs`](#package-std_msgs)
  * Maintainers: Marc Hanheide
  * Authors: Caroline Pantofaru
  * License: BSD
# [mongodb_store](https://github.com/strands-project/mongodb_store.git)
* Source Code: https://github.com/strands-project/mongodb_store.git
## Package **mongodb_store_msgs**
*The mongodb_store_msgs package*
  * Depends on pkgs: [`message_generation`](#package-message_generation)[`actionlib_msgs`](#package-actionlib_msgs)[`message_runtime`](#package-message_runtime)[`catkin`](#package-catkin)[`actionlib`](#package-actionlib)
  * Maintainers: Nick Hawes
  * Authors: Nick Hawes
  * License: MIT
## Package **libmongocxx_ros**
*A wrapper for the libmongocxx for mongodb_store*
  * Depends on pkgs: [`catkin`](#package-catkin)[`roscpp`](#package-roscpp)
  * Maintainers: Marc Hanheide
  * Authors: 
  * License: Apache
## Package **mongodb_store**
*A package to support MongoDB-based storage and analysis for data from a ROS system, eg. saved messages, configurations etc*
  * Depends on pkgs: [`mongodb_store_msgs`](#package-mongodb_store_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`std_srvs`](#package-std_srvs)[`std_msgs`](#package-std_msgs)[`topic_tools`](#package-topic_tools)[`rostest`](#package-rostest)[`geometry_msgs`](#package-geometry_msgs)[`message_generation`](#package-message_generation)[`rospy`](#package-rospy)[`libmongocxx_ros`](#package-libmongocxx_ros)
  * Maintainers: Chris Burbridge, Nick Hawes
  * Authors: Chris Burbridge, Nick Hawes
  * License: MIT
# [iliad_distribution](https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git)
* Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git
## Package **iliad_restricted**
*A meta package for the restricted ILIAD distribution*
  * Depends on pkgs: [`iliad_distribution`](#package-iliad_distribution)[`iliad_smp`](#package-iliad_smp)[`catkin`](#package-catkin)
  * Maintainers: Marc Hanheide
  * Authors: 
  * License: MIT
## Package **iliad_distribution**
*A meta package for the entire ILIAD distribution*
  * Depends on pkgs: [`hrsi_velocity_costmaps`](#package-hrsi_velocity_costmaps)[`frongo`](#package-frongo)[`catkin`](#package-catkin)[`navigation_oru`](#package-navigation_oru)[`spencer_people_tracking_full`](#package-spencer_people_tracking_full)[`hrsi_launch`](#package-hrsi_launch)[`frongoweb`](#package-frongoweb)
  * Maintainers: Marc Hanheide
  * Authors: 
  * License: MIT
# [spencer_people_tracking](https://github.com/lcas/spencer_people_tracking.git)
* Source Code: https://github.com/lcas/spencer_people_tracking.git
## Package **spencer_perception_mocks**
*Perception Mock components for SPENCER*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`spencer_vision_msgs`](#package-spencer_vision_msgs)[`roslib`](#package-roslib)[`std_msgs`](#package-std_msgs)[`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)[`rospy`](#package-rospy)[`sensor_msgs`](#package-sensor_msgs)[`geometry_msgs`](#package-geometry_msgs)
  * Maintainers: Dr. Mock
  * Authors: 
  * License: BSD
## Package **spencer_control_msgs**
*Messages used for controlling the SPENCER robot platform.*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_generation`](#package-message_generation)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **spencer_tracking_utils**
*Utilities for filtering spencer_tracking_msgs/TrackedPersons output of a person tracker*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`roslib`](#package-roslib)[`eigen_conversions`](#package-eigen_conversions)[`cmake_modules`](#package-cmake_modules)[`rospy`](#package-rospy)[`tf`](#package-tf)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **srl_tracking_exporter**
*Various exporters e.g. for SVG renderings*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roslib`](#package-roslib)[`eigen_conversions`](#package-eigen_conversions)[`message_generation`](#package-message_generation)[`rospy`](#package-rospy)[`tf`](#package-tf)[`tf_conversions`](#package-tf_conversions)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **spencer_people_tracking_full**
*A metapackage which depends on all subpackages of the SPENCER People Tracking Framework.*
  * Depends on pkgs: [`spencer_perception_mocks`](#package-spencer_perception_mocks)[`spencer_control_msgs`](#package-spencer_control_msgs)[`spencer_tracking_utils`](#package-spencer_tracking_utils)[`rwth_ground_plane`](#package-rwth_ground_plane)[`catkin`](#package-catkin)[`srl_tracking_logfile_import`](#package-srl_tracking_logfile_import)[`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)[`srl_tracking_exporter`](#package-srl_tracking_exporter)[`srl_laser_segmentation`](#package-srl_laser_segmentation)[`pcl_people_detector`](#package-pcl_people_detector)[`spencer_leg_detector_wrapper`](#package-spencer_leg_detector_wrapper)[`srl_laser_detectors`](#package-srl_laser_detectors)[`spencer_tracking_metrics`](#package-spencer_tracking_metrics)[`srl_laser_features`](#package-srl_laser_features)[`track_annotation_tool`](#package-track_annotation_tool)[`spencer_group_tracking`](#package-spencer_group_tracking)[`spencer_diagnostics`](#package-spencer_diagnostics)[`video_to_bagfile`](#package-video_to_bagfile)[`spencer_detected_person_conversion`](#package-spencer_detected_person_conversion)[`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs)[`spencer_tracking_rviz_plugin`](#package-spencer_tracking_rviz_plugin)[`rwth_ground_hog`](#package-rwth_ground_hog)[`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)[`spencer_people_tracking_launch`](#package-spencer_people_tracking_launch)[`srl_nearest_neighbor_tracker`](#package-srl_nearest_neighbor_tracker)[`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`spencer_social_relations`](#package-spencer_social_relations)[`spencer_vision_msgs`](#package-spencer_vision_msgs)[`spencer_bagfile_tools`](#package-spencer_bagfile_tools)[`spencer_detected_person_association`](#package-spencer_detected_person_association)[`rwth_upper_body_detector`](#package-rwth_upper_body_detector)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **pcl_people_detector**
*ROS wrapper for the ground-based people detector from the PCL library, based upon the implementation provided by M. Munaro, F. Basso and E. Menegatti. "Tracking people within groups with RGB-D data". In Proceedings of the International Conference on Intelligent Robots and Systems (IROS) 2012, Vilamoura (Portugal), 2012.*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`spencer_vision_msgs`](#package-spencer_vision_msgs)[`roslib`](#package-roslib)[`eigen_conversions`](#package-eigen_conversions)[`cmake_modules`](#package-cmake_modules)[`visualization_msgs`](#package-visualization_msgs)[`pcl_conversions`](#package-pcl_conversions)[`tf_conversions`](#package-tf_conversions)
  * Maintainers: Timm Linder
  * Authors: Matteo Munaro, Timm Linder, Timm Linder
  * License: BSD
## Package **spencer_leg_detector_wrapper**
*Wrapper that integrates the leg_detector from wg-perception into the SPENCER people tracking framework. The leg_detector needs to be installed separately from https://github.com/wg-perception/people.*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **srl_tracking_logfile_import**
*Imports old CARMEN logfiles containing laser scans and annotations, and allows to publish them as ROS topics*
  * Depends on pkgs: [`tf`](#package-tf)[`catkin`](#package-catkin)[`roslib`](#package-roslib)[`srl_laser_segmentation`](#package-srl_laser_segmentation)[`rospy`](#package-rospy)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **spencer_group_tracking**
*SPENCER components for tracking groups of persons*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`tf`](#package-tf)[`rospy`](#package-rospy)[`roslib`](#package-roslib)[`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **spencer_tracking_msgs**
*Messages used for Person Detection and Tracking*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_generation`](#package-message_generation)[`geometry_msgs`](#package-geometry_msgs)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)
  * Maintainers: Timm Linder, Stefan Breuers, Lucas Beyer
  * Authors: Timm Linder, Stefan Breuers, Lucas Beyer
  * License: TODO
## Package **spencer_detected_person_conversion**
*Converter scripts for converting geometry_msgs/PoseArray or people_msgs/PositionMeasurementArray to spencer_tracking_msgs/DetectedPersons, and vice versa.*
  * Depends on pkgs: [`catkin`](#package-catkin)[`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`roslib`](#package-roslib)[`rospy`](#package-rospy)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **spencer_people_tracking_launch**
*Launch files for multi-modal people tracking on the SPENCER robot platform*
  * Depends on pkgs: [`srl_nearest_neighbor_tracker`](#package-srl_nearest_neighbor_tracker)[`catkin`](#package-catkin)[`spencer_detected_person_association`](#package-spencer_detected_person_association)[`roslib`](#package-roslib)[`spencer_tracking_rviz_plugin`](#package-spencer_tracking_rviz_plugin)[`jsk_rviz_plugins`](#package-jsk_rviz_plugins)
  * Maintainers: Timm Linder
  * Authors: Timm Linder, Stefan Breuers
  * License: BSD
## Package **rwth_ground_hog**
*The ground_hog package*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_filters`](#package-message_filters)[`roslib`](#package-roslib)[`std_msgs`](#package-std_msgs)[`image_transport`](#package-image_transport)[`spencer_diagnostics`](#package-spencer_diagnostics)[`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs)[`rospy`](#package-rospy)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup, Dennis Mitzel
  * License: GPLv3
## Package **srl_nearest_neighbor_tracker**
*Nearest-neighbor person tracker*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roslib`](#package-roslib)[`srl_laser_segmentation`](#package-srl_laser_segmentation)[`eigen_conversions`](#package-eigen_conversions)[`spencer_diagnostics`](#package-spencer_diagnostics)[`cmake_modules`](#package-cmake_modules)[`angles`](#package-angles)[`tf`](#package-tf)[`tf_conversions`](#package-tf_conversions)
  * Maintainers: Timm Linder
  * Authors: Timm Linder, Fabian Girrbach
  * License: BSD
## Package **spencer_social_relations**
*Calculates various kinds of spencer_social_relation_msgs/SocialRelations from spencer_tracking_msgs/TrackedPersons*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`roslib`](#package-roslib)[`eigen_conversions`](#package-eigen_conversions)[`cmake_modules`](#package-cmake_modules)[`rospy`](#package-rospy)[`tf`](#package-tf)[`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **spencer_social_relation_msgs**
*Messages used for Social Activity Detection and Social Relation Analysis*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`std_msgs`](#package-std_msgs)[`message_runtime`](#package-message_runtime)[`sensor_msgs`](#package-sensor_msgs)[`geometry_msgs`](#package-geometry_msgs)[`message_generation`](#package-message_generation)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: TODO
## Package **spencer_tracking_rviz_plugin**
*RViz plugin for visualizing tracked and detected persons and groups*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`rviz`](#package-rviz)[`roslib`](#package-roslib)[`spencer_social_relation_msgs`](#package-spencer_social_relation_msgs)[`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: TODO; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)
## Package **rwth_ground_plane**
*The rwth_ground_plane package*
  * Depends on pkgs: [`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_filters`](#package-message_filters)[`sensor_msgs`](#package-sensor_msgs)[`roslib`](#package-roslib)[`std_msgs`](#package-std_msgs)[`image_transport`](#package-image_transport)[`spencer_diagnostics`](#package-spencer_diagnostics)[`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs)[`tf`](#package-tf)[`cv_bridge`](#package-cv_bridge)
  * Maintainers: Dennis Mitzel, Christian Dondrup
  * Authors: Christian Dondrup, Dennis Mitzel
  * License: TODO
## Package **spencer_tracking_metrics**
*Wrappers for CLEAR MOT and OSPA (multi-object tracking) metrics which use the SPENCER message definitions*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`message_filters`](#package-message_filters)[`tf`](#package-tf)[`rospy`](#package-rospy)[`roslib`](#package-roslib)[`sensor_msgs`](#package-sensor_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder, Fabian Girrbach, Other authors (for actual CLEAR MOT and OSPA implementations)
  * License: For research use only (PyMot licensing is unclear)
## Package **track_annotation_tool**
*Standalone tool and supplementary RViz plugin for annotating person tracks*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`rviz`](#package-rviz)[`rqt_gui`](#package-rqt_gui)[`rqt_gui_py`](#package-rqt_gui_py)[`spencer_human_attribute_msgs`](#package-spencer_human_attribute_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)
## Package **srl_laser_segmentation**
*Messages and algorithms + ROS nodes for segmentation and annotation of laserscans*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`std_msgs`](#package-std_msgs)[`message_runtime`](#package-message_runtime)[`sensor_msgs`](#package-sensor_msgs)[`eigen_conversions`](#package-eigen_conversions)[`visualization_msgs`](#package-visualization_msgs)[`message_generation`](#package-message_generation)
  * Maintainers: Timm Linder
  * Authors: Matthias Luber, Timm Linder
  * License: BSD
## Package **spencer_diagnostics**
*Easy-to-use diagnostic tools (e.g. MonitoredPublisher) that publish diagnostic_msgs/DiagnosticArray messages which can be processed by diagnostic_aggregator and displayed by rqt_runtime_monitor or rqt_robot_monitor.*
  * Depends on pkgs: [`spencer_control_msgs`](#package-spencer_control_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`diagnostic_updater`](#package-diagnostic_updater)[`tf`](#package-tf)[`roslib`](#package-roslib)[`diagnostic_msgs`](#package-diagnostic_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: BSD
## Package **srl_laser_detectors**
*Person detectors for laser range data*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_filters`](#package-message_filters)[`sensor_msgs`](#package-sensor_msgs)[`message_runtime`](#package-message_runtime)[`srl_laser_segmentation`](#package-srl_laser_segmentation)[`eigen_conversions`](#package-eigen_conversions)[`spencer_diagnostics`](#package-spencer_diagnostics)[`message_generation`](#package-message_generation)[`srl_laser_features`](#package-srl_laser_features)
  * Maintainers: Timm Linder
  * Authors: Matthias Luber, Kai O. Arras, Timm Linder
  * License: BSD
## Package **srl_laser_features**
*Features that can be calculated on segments of laser range data, based upon the features described in Matthias Luber's PhD thesis*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`eigen_conversions`](#package-eigen_conversions)
  * Maintainers: Timm Linder
  * Authors: Kai O. Arras, Matthias Luber, Timm Linder
  * License: BSD
## Package **spencer_bagfile_tools**
*spencer_bagfile_tools*
  * Depends on pkgs: [`image_geometry`](#package-image_geometry)[`dynamic_reconfigure`](#package-dynamic_reconfigure)[`catkin`](#package-catkin)[`sensor_msgs`](#package-sensor_msgs)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`image_transport`](#package-image_transport)[`message_generation`](#package-message_generation)[`rospy`](#package-rospy)[`cv_bridge`](#package-cv_bridge)[`nav_msgs`](#package-nav_msgs)[`compressed_depth_image_transport`](#package-compressed_depth_image_transport)[`roscpp`](#package-roscpp)[`roslib`](#package-roslib)[`camera_calibration_parsers`](#package-camera_calibration_parsers)[`geometry_msgs`](#package-geometry_msgs)[`compressed_image_transport`](#package-compressed_image_transport)[`tf`](#package-tf)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **video_to_bagfile**
*Converts video files (e.g. *.mov, *.avi) into ROS bagfiles.*
  * Depends on pkgs: [`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`rospy`](#package-rospy)[`roslib`](#package-roslib)[`cv_bridge`](#package-cv_bridge)[`rosbag`](#package-rosbag)[`image_transport`](#package-image_transport)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **spencer_vision_msgs**
*Messages used for Vision-related tasks in SPENCER*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`sensor_msgs`](#package-sensor_msgs)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`geometry_msgs`](#package-geometry_msgs)[`message_generation`](#package-message_generation)
  * Maintainers: Lucas Beyer, Stefan Breuers, Timm Linder
  * Authors: Timm Linder, Stefan Breuers, Lucas Beyer
  * License: TODO
## Package **spencer_human_attribute_msgs**
*Messages used for Human Attribute Recognition*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_generation`](#package-message_generation)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)
  * Maintainers: Timm Linder
  * Authors: Timm Linder
  * License: TODO
## Package **rwth_perception_people_msgs**
*The rwth_perception_people_msgs package*
  * Depends on pkgs: [`message_generation`](#package-message_generation)[`catkin`](#package-catkin)[`roslib`](#package-roslib)[`geometry_msgs`](#package-geometry_msgs)[`std_msgs`](#package-std_msgs)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup, Dennis Mitzel
  * License: TODO
## Package **spencer_detected_person_association**
*Provides C++ nodelets for fusing spencer_tracking_msgs/DetectedPersons messages output by different detectors, associating detected persons with tracked persons, and associating persons detected by a single detector with fused detections in the form of spencer_tracking_msgs/CompositeDetectedPersons messages.*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_filters`](#package-message_filters)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`eigen_conversions`](#package-eigen_conversions)[`cmake_modules`](#package-cmake_modules)[`rospy`](#package-rospy)[`message_generation`](#package-message_generation)[`nodelet`](#package-nodelet)[`tf_conversions`](#package-tf_conversions)
  * Maintainers: Timm Linder
  * Authors: 
  * License: BSD
## Package **rwth_upper_body_detector**
*The upper_body_detector package*
  * Depends on pkgs: [`spencer_tracking_msgs`](#package-spencer_tracking_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`sensor_msgs`](#package-sensor_msgs)[`roslib`](#package-roslib)[`std_msgs`](#package-std_msgs)[`image_transport`](#package-image_transport)[`spencer_diagnostics`](#package-spencer_diagnostics)[`rwth_perception_people_msgs`](#package-rwth_perception_people_msgs)[`geometry_msgs`](#package-geometry_msgs)[`cv_bridge`](#package-cv_bridge)
  * Maintainers: Stefan Breuers
  * Authors: Christian Dondrup, Dennis Mitzel
  * License: Academic/research use only
# [strands_perception_people](https://github.com/strands-project/strands_perception_people.git)
* Source Code: https://github.com/strands-project/strands_perception_people.git
## Package **bayes_people_tracker**
*The bayes_people_tracker package*
  * Depends on pkgs: [`bayes_tracking`](#package-bayes_tracking)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`tf`](#package-tf)[`geometry_msgs`](#package-geometry_msgs)[`people_msgs`](#package-people_msgs)[`visualization_msgs`](#package-visualization_msgs)[`message_generation`](#package-message_generation)[`rosbag_migration_rule`](#package-rosbag_migration_rule)
  * Maintainers: Marc Hanheide
  * Authors: Christian Dondrup
  * License: MIT
# [oru_navigation](https://github.com/OrebroUniversity/navigation_oru-release.git)
* Source Code: https://github.com/OrebroUniversity/navigation_oru-release.git
## Package **orunav_constraint_extract**
*The orunav_constraint_extract package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`tf`](#package-tf)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **cititruck_description**
*The cititruck_description package*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_params**
*The orunav_params package*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_msgs**
*The orunav_msgs package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`message_generation`](#package-message_generation)[`geometry_msgs`](#package-geometry_msgs)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)
  * Maintainers: Henrik Andreasson, Federico Pecora
  * Authors: 
  * License: TODO
## Package **orunav_debug**
*The orunav_debug package*
  * Depends on pkgs: [`orunav_node_utils`](#package-orunav_node_utils)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`tf`](#package-tf)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_motion_planner**
*The orunav_motion_planner package, the core was developped by Marcello Cirillo*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`visualization_msgs`](#package-visualization_msgs)[`cv_bridge`](#package-cv_bridge)
  * Maintainers: Marcello Cirillo
  * Authors: 
  * License: TODO
## Package **gazebo_worlds_oru**
*The gazebo_worlds_oru package*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_conversions**
*The orunav_conversions package*
  * Depends on pkgs: [`tf`](#package-tf)[`orunav_msgs`](#package-orunav_msgs)[`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_pallet_detection_sdf**
*The orunav_pallet_detection_sdf package, based on the SDF implementation by Daniel Canelhas*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`cv_bridge`](#package-cv_bridge)[`tf_conversions`](#package-tf_conversions)[`pcl_ros`](#package-pcl_ros)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_trajectory_processor**
*The orunav_trajectory_processor package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`tf`](#package-tf)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_path_pool**
*The orunav_path_pool package - utilize .wef files (file format that the drawing layout tool exports) - see the README.txt*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`visualization_msgs`](#package-visualization_msgs)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_node_utils**
*The orunav_node_utils package*
  * Depends on pkgs: [`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_rviz`](#package-orunav_rviz)[`orunav_msgs`](#package-orunav_msgs)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **cititruck_teleop**
*The cititruck_teleop package*
  * Depends on pkgs: [`tf`](#package-tf)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_geometry**
*The orunav_geometry package*
  * Depends on pkgs: [`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`catkin`](#package-catkin)[`angles`](#package-angles)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_rviz**
*The orunav_rviz package*
  * Depends on pkgs: [`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`catkin`](#package-catkin)[`orunav_conversions`](#package-orunav_conversions)[`tf`](#package-tf)[`visualization_msgs`](#package-visualization_msgs)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **navigation_oru**
*The navigation_oru package, AASS, Orebro University*
  * Depends on pkgs: [`orunav_constraint_extract`](#package-orunav_constraint_extract)[`map_server`](#package-map_server)[`orunav_msgs`](#package-orunav_msgs)[`catkin`](#package-catkin)[`orunav_params`](#package-orunav_params)[`orunav_trajectory_processor`](#package-orunav_trajectory_processor)[`cititruck_teleop`](#package-cititruck_teleop)[`orunav_geometry`](#package-orunav_geometry)[`gazebo_plugins_oru`](#package-gazebo_plugins_oru)[`orunav_rviz`](#package-orunav_rviz)[`orunav_rosbag_tools`](#package-orunav_rosbag_tools)[`orunav_motion_planner`](#package-orunav_motion_planner)[`orunav_path_pool`](#package-orunav_path_pool)[`cititruck_description`](#package-cititruck_description)[`gazebo_models_oru`](#package-gazebo_models_oru)[`orunav_mpc`](#package-orunav_mpc)[`orunav_node_utils`](#package-orunav_node_utils)[`orunav_pallet_detection_sdf`](#package-orunav_pallet_detection_sdf)[`orunav_launch`](#package-orunav_launch)[`gazebo_worlds_oru`](#package-gazebo_worlds_oru)[`orunav_conversions`](#package-orunav_conversions)[`orunav_debug`](#package-orunav_debug)[`orunav_path_smoother`](#package-orunav_path_smoother)[`euro_pallet`](#package-euro_pallet)[`orunav_coordinator_fake`](#package-orunav_coordinator_fake)[`orunav_generic`](#package-orunav_generic)[`orunav_vehicle_execution`](#package-orunav_vehicle_execution)[`orunav_fork_control`](#package-orunav_fork_control)[`cititruck_gazebo`](#package-cititruck_gazebo)
  * Maintainers: Henrik Andreasson
  * Authors: Henrik Andreasson, Federico Pecora, Todor Stoyanov, Marcello Cirillo, Daniel Canelhas, Alexander Sherikov, Dimitar Dimitrov
  * License: TODO
## Package **orunav_rosbag_tools**
*The orunav_rosbag_tools package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`rosconsole`](#package-rosconsole)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`eigen_conversions`](#package-eigen_conversions)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`tf`](#package-tf)[`pcl_conversions`](#package-pcl_conversions)[`rosbag`](#package-rosbag)[`tf_conversions`](#package-tf_conversions)[`pcl_ros`](#package-pcl_ros)
  * Maintainers: han
  * Authors: 
  * License: TODO
## Package **orunav_mpc**
*The orunav_mpc package, originally implemented by Alexander Sherikov*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`sensor_msgs`](#package-sensor_msgs)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`tf`](#package-tf)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **gazebo_models_oru**
*gazebo_models_oru*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **gazebo_plugins_oru**
*The gazebo_plugins_oru package*
  * Depends on pkgs: [`catkin`](#package-catkin)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`rospy`](#package-rospy)[`roscpp`](#package-roscpp)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_launch**
*The orunav_launch package*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **euro_pallet**
*The euro_pallet package*
  * Depends on pkgs: [`visualization_msgs`](#package-visualization_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`resource_retriever`](#package-resource_retriever)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_path_smoother**
*The orunav_path_smoother package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`orunav_constraint_extract`](#package-orunav_constraint_extract)[`orunav_trajectory_processor`](#package-orunav_trajectory_processor)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`acado`](#package-acado)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_coordinator_fake**
*The orunav_coordinator_fake package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`visualization_msgs`](#package-visualization_msgs)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_generic**
*The orunav_generic package*
  * Depends on pkgs: [`cmake_modules`](#package-cmake_modules)[`catkin`](#package-catkin)[`angles`](#package-angles)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **orunav_vehicle_execution**
*The orunav_vehicle_execution package*
  * Depends on pkgs: [`orunav_constraint_extract`](#package-orunav_constraint_extract)[`orunav_trajectory_processor`](#package-orunav_trajectory_processor)[`catkin`](#package-catkin)[`sensor_msgs`](#package-sensor_msgs)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`orunav_geometry`](#package-orunav_geometry)[`cmake_modules`](#package-cmake_modules)[`orunav_rviz`](#package-orunav_rviz)[`nav_msgs`](#package-nav_msgs)[`orunav_node_utils`](#package-orunav_node_utils)[`laser_geometry`](#package-laser_geometry)[`std_srvs`](#package-std_srvs)[`roscpp`](#package-roscpp)[`orunav_conversions`](#package-orunav_conversions)[`orunav_generic`](#package-orunav_generic)[`tf`](#package-tf)
  * Maintainers: Henrik Andreasson, Federico Pecora
  * Authors: 
  * License: TODO
## Package **orunav_fork_control**
*The orunav_fork_control package*
  * Depends on pkgs: [`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`orunav_msgs`](#package-orunav_msgs)[`std_msgs`](#package-std_msgs)[`cmake_modules`](#package-cmake_modules)[`orunav_generic`](#package-orunav_generic)[`orunav_rviz`](#package-orunav_rviz)[`visualization_msgs`](#package-visualization_msgs)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
## Package **cititruck_gazebo**
*The cititruck_gazebo package*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Henrik Andreasson
  * Authors: 
  * License: TODO
# [strands_qsr_lib](https://github.com/strands-project/strands_qsr_lib.git)
* Source Code: https://github.com/strands-project/strands_qsr_lib.git
## Package **qsr_lib**
*The qsr_lib package*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`rostest`](#package-rostest)[`rospy`](#package-rospy)[`rosunit`](#package-rosunit)[`message_generation`](#package-message_generation)
  * Maintainers: Yiannis Gatsoulis, Marc Hanheide
  * Authors: 
  * License: MIT
## Package **qsr_prob_rep**
*The qsr_prob_rep package*
  * Depends on pkgs: [`roslib`](#package-roslib)[`catkin`](#package-catkin)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`rostest`](#package-rostest)[`rospy`](#package-rospy)[`rosunit`](#package-rosunit)[`message_generation`](#package-message_generation)[`std_srvs`](#package-std_srvs)
  * Maintainers: Marc Hanheide
  * Authors: Christian Dondrup
  * License: GPLv2
# [iliad_smp](https://gitsvn-nt.oru.se/iliad/software/iliad_smp.git)
* Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_smp.git
## Package **iliad_smp**
*The iliad_smp package*
  * Depends on pkgs: [`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`roscpp`](#package-roscpp)[`costmap_2d`](#package-costmap_2d)[`orunav_conversions`](#package-orunav_conversions)[`orunav_msgs`](#package-orunav_msgs)[`orunav_geometry`](#package-orunav_geometry)[`orunav_generic`](#package-orunav_generic)[`geometry_msgs`](#package-geometry_msgs)[`visualization_msgs`](#package-visualization_msgs)[`ompl`](#package-ompl)[`jsk_recognition_msgs`](#package-jsk_recognition_msgs)[`base_local_planner`](#package-base_local_planner)[`orunav_rviz`](#package-orunav_rviz)
  * Maintainers: Luigi.Palmieri
  * Authors: 
  * License: Proprietary
# [strands_hri](https://github.com/strands-project/strands_hri.git)
* Source Code: https://github.com/strands-project/strands_hri.git
## Package **hrsi_state_prediction**
*The hrsi_state_prediction package*
  * Depends on pkgs: [`catkin`](#package-catkin)[`hrsi_representation`](#package-hrsi_representation)[`message_generation`](#package-message_generation)[`rospy`](#package-rospy)[`message_runtime`](#package-message_runtime)[`std_msgs`](#package-std_msgs)[`qsr_prob_rep`](#package-qsr_prob_rep)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup
  * License: MIT
## Package **hrsi_velocity_costmaps**
*The hrsi_velocity_costmap package*
  * Depends on pkgs: [`dynamic_reconfigure`](#package-dynamic_reconfigure)[`nav_msgs`](#package-nav_msgs)[`catkin`](#package-catkin)[`message_filters`](#package-message_filters)[`bayes_people_tracker`](#package-bayes_people_tracker)[`hrsi_state_prediction`](#package-hrsi_state_prediction)[`rospy`](#package-rospy)[`hrsi_representation`](#package-hrsi_representation)[`geometry_msgs`](#package-geometry_msgs)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup
  * License: MIT
## Package **hrsi_launch**
*The hrsi_launch package*
  * Depends on pkgs: [`hrsi_state_prediction`](#package-hrsi_state_prediction)[`catkin`](#package-catkin)[`hrsi_representation`](#package-hrsi_representation)[`qsr_lib`](#package-qsr_lib)[`qsr_prob_rep`](#package-qsr_prob_rep)[`hrsi_velocity_costmaps`](#package-hrsi_velocity_costmaps)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup
  * License: MIT
## Package **hrsi_representation**
*The hrsi_representation package*
  * Depends on pkgs: [`dynamic_reconfigure`](#package-dynamic_reconfigure)[`nav_msgs`](#package-nav_msgs)[`roslib`](#package-roslib)[`catkin`](#package-catkin)[`qsr_lib`](#package-qsr_lib)[`std_msgs`](#package-std_msgs)[`bayes_people_tracker`](#package-bayes_people_tracker)[`sensor_msgs`](#package-sensor_msgs)[`rostest`](#package-rostest)[`geometry_msgs`](#package-geometry_msgs)[`rosunit`](#package-rosunit)[`rospy`](#package-rospy)
  * Maintainers: Christian Dondrup
  * Authors: Christian Dondrup
  * License: MIT
# [acado](https://github.com/LCAS/acado.git)
* Source Code: https://github.com/LCAS/acado.git
## Package **acado**
*ACADO Toolkit*
  * Depends on pkgs: [`catkin`](#package-catkin)
  * Maintainers: Marc Hanheide
  * Authors: 
  * License: LGPLv3

