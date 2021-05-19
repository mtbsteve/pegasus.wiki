## Installation
In order to communicate to mavlink through mavros, make sure you have opened a UDP port in your mavlink-router. Edit `~/start_mavlink-router/mavlink-router.conf` and add the following lines at the end:
```
[UdpEndpoint to_ros]
Mode = Normal
Address = 127.0.0.1
Port = 14855
```

Next, create a catkin workspace and navigate to the src directory:
```
cd ~/cd $CATKIN_WS/src
mkdir zed_yolo && cd zed_yolo
git clone --recursive https://github.com/mtbsteve/pegasus.git
cd ..
catkin build zed_yolo -DCMAKE_BUILD_TYPE=Release
```
This project provides two ROS nodes, `zed_yolo zed_yolo_node.py` and `zed_yolo zed_ros_to_mavlink.py`. The first node generates a point cloud and the left camera image from by the ZED camaera stereo images. It runs the darknet-yolo detection and creates three ROS topics:
```
/darknet_ros/color_image the left camera image with the distance to the next obstacle information in the the center of the image
/darknet_ros/detection_image  the yolo view with the detected objects marked with a bounding box and average distance information from the camera
/darknet_ros/distance_array  the information needed by the OBSTACLE_DISTANCE function of Mavlink
```
The image topics can be streamed with the ROS to RTSP node to any RTSP video stream capable ground station, eg QGroundControl, Mission Planner or Solex.

The `zed_yolo zed_ros_to_mavlink.py` node reads from the /darknet_ros/distance_array topic and passes the information on to the Flight Controller.

To start:
```
# start the ROS to RTSP streaming node
roslaunch ros_rtsp rtsp_streams.launch
# launch the YOLO detection and image node
roscore &
rosrun zed_yolo zed_yolo_node.py
# launch the Mavlink communication node
rosrun zed_yolo zed_ros_to_mavlink.py
```
## Control
You may use Solex as your groundstation along with SolexCC for the contro