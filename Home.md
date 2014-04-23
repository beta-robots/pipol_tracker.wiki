<!DOCTYPE html>
<html>
<body>
<div id="container" style="width:100%">
  <div id="header" style="background-color:#FFA500;">
  <h3 style="margin-bottom:20px;margin-left:10px">Main Title of Web Page</h1></div>
  <div id="menu" style="background-color:#FFD700;height:200px;width:100px;float:left;">
    <b>Menu</b><br>
    HTML<br>
    CSS<br>
    JavaScript
  </div>
  <div id="content" style="background-color:#EEEEEE;height:200px;width:400px;float:left;">
    Content goes here
  </div>
  <div id="footer" style="background-color:#FFA500;clear:both;text-align:center;">
    Copyright © W3Schools.com
  </div>
</div>
</body>
</html>

<table>
    <tr>
        <td> 
Pipol Tracker is a multi-target and multi-detector people tracker for mobile robots. It is based on particle filtering, launching such a particle filter for each new target it tracks. As inputs, it requires an odometry source and at least a leg detector (usually come from laser scans). Currently, it also fuses detections from a visual body detector and a visual face detector. 
The package is fully integrated with new ROS-Hydro and its catkin build system.
        </td>
        <td> 
<img width="402" alt="pipol tracker picture" src="http://www.beta-robots.com/gitHubImgs/pipol_tracker.png">
        </td>
    </tr>
</table>

### Required library dependencies: 
* Developed and Tested under [Ubuntu 12.04 LTS] (http://www.ubuntu.com)
* [ROS-Hydro] (http://www.ros.org)
* [OpenCV](http://opencv.org/). (Already included with ROS)
* [Eigen3] (http://eigen.tuxfamily.org). Linear algebra. Header-only library.
* [pal_vision_msgs] (https://github.com/pal-robotics/pal_msgs/tree/hydro-devel/pal_vision_msgs). ROS messages from [PAL robotics] (http://www.pal-robotics.com/).

##### Checking dependencies and previous set-up
```shell
$ rosversion -d //Check your ROS version is "hydro"
$ locate signature_of_eigen3_matrix_library //finds where Eigen3 headers are. Usually at /usr/local/include/eigen3
$ export EIGEN3_INCLUDE_DIR=[my_path_to_eigen3] //usually [my_path_to_eigen3]=/usr/local/include/eigen3
```
You can add the last export command to the ~/.bashrc file to be valid for all bash sessions. 
```shell
$ echo export EIGEN3_INCLUDE_DIR=[my_path_to_eigen3] >> ~/.bashrc
```

### How to get and build the code
```shell
$ Move to your ROS-WS/src
$ git clone https://github.com/beta-robots/pipol_tracker.git
$ cd ..
$ catkin_make --only-pkg-with-deps pipol_tracker_pkg
$ roscd pipol_tracker_pkg/launch
$ roslauch LAUNCH_FILE_NAME.launch
```

### Output Messages
##### [MarkerArray.msg] (http://wiki.ros.org/rviz/DisplayTypes/Marker)
A set of markers very useful for debugging purposes, such as particles, leg and body detections, and targets coloured according their status.

##### [personArray.msg] (https://github.com/beta-robots/pipol_tracker/blob/master/msg/personArray.msg)
The set of targets/persons being tracked. It is a [Header] (http://docs.ros.org/hydro/api/std_msgs/html/msg/Header.html) with an array of [person] (https://github.com/beta-robots/pipol_tracker/blob/master/msg/person.msg)'s. Each person holds the following:
* an ID, which should be the same for a given person (that is the main goal and difficulty!)
* a status, which indicates a friendship degree between the target and the robot. 
* (x,y), a 2D position, expressed in robot-centered coordinates (base_link)
* (vx,vy), a 2D velocity, expressed in robot-centered coordinates (base_link)
* a 4x4 covariance matrix, expressing the uncertainty of the above 4 estimated values.

### Learn More
Click [here] (http://www.beta-robots.com/reemATiri.html) to learn more about how the tracker works. 

