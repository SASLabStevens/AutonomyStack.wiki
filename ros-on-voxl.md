
- [setup](https://docs.modalai.com/setup-ros-on-voxl/) ros on VOXL
   check if `voxl-utils` package is pre-installed. `voxl-utils` should install the script `my_ros_env.sh` to /home/ which sources the normal `/opt/ros/noetic/setup.bash` script to configure the ROS environment variables.

-


### ROS on VOXL2
- Before following the step in the link, voxel need to properly connected with internet. (check the internet connection `ping 8.8.8.8`

[setup](https://docs.modalai.com/setup-ros-on-voxl-2/#install-ros) ros on VOXL2.

**Launch : **
``. /opt/ros/melodic/setup.sh``

**run [voxl_mpa_to_ros](https://gitlab.com/voxl-public/voxl-sdk/utilities/voxl-mpa-to-ros) node : **
``roslaunch voxl_mpa_to_ros voxl_mpa_to_ros.launch``