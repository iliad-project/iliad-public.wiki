This is an overview of repositories and packages that form part of the `strands_hri_launch` distribution. Included are all repositories and packages that `strands_hri_launch` depends on and are hosted under one of the following organisations:
* [lcas](https://github.com/lcas)
* [strands-project](https://github.com/strands-project)

_This page is auto-generated for ROS distribution `kinetic`._


---

# [bayes_tracking](https://github.com/LCAS/bayestracking.git)
Source Code: https://github.com/LCAS/bayestracking.git (branch: master)


## `rosinstall` definition:

```
- git:
    local-name: bayes_tracking
    uri: https://github.com/LCAS/bayestracking.git
    version: master
```

## Included Packages:
| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_tracking](apt://ros-kinetic-bayes-tracking) | Christian Dondrup, Marc Hanheide | Nicola Bellotto | MIT | [`catkin`](#) , [`cv_bridge`](#)  |
---

# [strands_hri](https://github.com/strands-project/strands_hri.git)
Source Code: https://github.com/strands-project/strands_hri.git (branch: kinetic-devel)


## `rosinstall` definition:

```
- git:
    local-name: strands_hri
    uri: https://github.com/strands-project/strands_hri.git
    version: kinetic-devel
```

## Included Packages:
| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [strands_hri_launch](apt://ros-kinetic-strands-hri-launch) | Christian Dondrup | Christian Dondrup | MIT | [`pose_extractor`](#strands_apps) , [`catkin`](#) , [`strands_human_aware_navigation`](#strands_hri) , [`strands_gazing`](#strands_hri)  |
| [strands_human_aware_navigation](apt://ros-kinetic-strands-human-aware-navigation) | Christian Dondrup | Christian Dondrup | MIT | [`dynamic_reconfigure`](#) , [`catkin`](#) , [`roscpp`](#) , [`message_filters`](#) , [`dwa_local_planner`](#) , [`actionlib`](#) , [`bayes_people_tracker`](#strands_perception_people) , [`geometry_msgs`](#) , [`move_base_msgs`](#) , [`rospy`](#) , [`actionlib_msgs`](#) , [`strands_gazing`](#strands_hri)  |
| [strands_gazing](apt://ros-kinetic-strands-gazing) | Christian Dondrup | Christian Dondrup | MIT | [`catkin`](#) , [`roscpp`](#) , [`std_msgs`](#) , [`actionlib`](#) , [`message_runtime`](#) , [`sensor_msgs`](#) , [`tf`](#) , [`geometry_msgs`](#) , [`message_generation`](#) , [`actionlib_msgs`](#)  |
---

# [strands_apps](https://github.com/strands-project/strands_apps.git)
Source Code: https://github.com/strands-project/strands_apps.git (branch: kinetic-devel)


## `rosinstall` definition:

```
- git:
    local-name: strands_apps
    uri: https://github.com/strands-project/strands_apps.git
    version: kinetic-devel
```

## Included Packages:
| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [pose_extractor](apt://ros-kinetic-pose-extractor) | Christian Dondrup | Christian Dondrup | MIT | [`nav_msgs`](#) , [`catkin`](#) , [`rospy`](#) , [`geometry_msgs`](#)  |
---

# [strands_perception_people](https://github.com/strands-project/strands_perception_people.git)
Source Code: https://github.com/strands-project/strands_perception_people.git (branch: kinetic-devel)


## `rosinstall` definition:

```
- git:
    local-name: strands_perception_people
    uri: https://github.com/strands-project/strands_perception_people.git
    version: kinetic-devel
```

## Included Packages:
| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [bayes_people_tracker](apt://ros-kinetic-bayes-people-tracker) | Marc Hanheide | Christian Dondrup | MIT | [`bayes_tracking`](#bayes_tracking) , [`catkin`](#) , [`roscpp`](#) , [`message_runtime`](#) , [`std_msgs`](#) , [`tf`](#) , [`geometry_msgs`](#) , [`people_msgs`](#people_detection) , [`visualization_msgs`](#) , [`message_generation`](#) , [`rosbag_migration_rule`](#)  |
---

# [people_detection](https://github.com/lcas/people_detection.git)
Source Code: https://github.com/lcas/people_detection.git (branch: kinetic-devel)


## `rosinstall` definition:

```
- git:
    local-name: people_detection
    uri: https://github.com/lcas/people_detection.git
    version: kinetic-devel
```

## Included Packages:
| package | maintainer | authors | licence | depends on |
| ------- | ---------- | ------- | ------- | ---------- |
| [people_msgs](apt://ros-kinetic-people-msgs) | Marc Hanheide | Caroline Pantofaru | BSD | [`message_generation`](#) , [`catkin`](#) , [`message_runtime`](#) , [`geometry_msgs`](#) , [`std_msgs`](#)  |

