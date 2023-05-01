

## Github Actions
[version control](https://stackoverflow.com/questions/70192880/how-to-know-what-version-of-a-github-action-to-use/70196496#70196496)

## Ros build 
[A universal build tool](https://design.ros2.org/articles/build_tool.html): Cmake,catkin, colcon.

### catkin
[conceptual overview](http://wiki.ros.org/catkin/conceptual_overview)

[sourcing](https://answers.ros.org/question/229365/do-i-really-need-to-source-catkin_wsdevelsetupbash/) `source ~/catkin_ws/devel/setup.bash`

catkin_make command not found executing by a dockerfile; [here](https://answers.ros.org/question/312577/catkin_make-command-not-found-executing-by-a-dockerfile/?answer=312730#post-id-312730) and [here](https://robotics.stackexchange.com/questions/21959/docker-dockerfile-bin-bash-catkin-init-workspace-catkin-make-command-not)

[catkin_make install](http://wiki.ros.org/catkin/Tutorials/using_a_workspace#Installing_Packages)

### .rosinstall

[How exactly does .rosinstall work?
](https://answers.ros.org/question/9213/how-exactly-does-rosinstall-work/)

### Coordinate Frames

[PX4](https://docs.px4.io/main/en/ros/external_position_estimation.html#reference-frames) uses FRD (X Forward, Y Right and Z Down) for the local body frame as well for the reference frame

ROS ([REP 105](https://www.ros.org/reps/rep-0105.html)) uses an x-axis:East, y-axis:North, and the z-axis:Up (ENU) inertial coordinate frame. 

In the SAL LAB' enclosed flight area, the T at the origin specifies the center of the world coordinate defined with the x-axis toward the desks, the y-axis toward the windows, and the z-axis oriented Upward.
