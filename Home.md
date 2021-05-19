# Installation
## Hardware
Any copter frame can be used. In this case, we use a Tarot 650 frame, equipped with a Pixhawk Cube and a Nvidia TX2 companion computer. The TX2 is mounted on an Auvidea J121 Carrier Board.

The 3D ZED camera is mounted on a simple 1-axis [gimbal] (https://github.com/mtbsteve/redtail/tree/master/tools/platforms/ZED_Gimbal) The needed printfiles for the 3D parts  can be found under the link. One axis is sufficient to level the camera around the nick-axis. We do not need the roll or yaw axis stabilization since we won't create cinema-grade footage anyway and we do want to keep the weight as low as possible.

![The ZED 1 - axis gimbal](https://github.com/mtbsteve/redtail/blob/master/tools/images/image0.jpeg)

## Software
### Jetson setup
The NVIDIA Jetson platform is used to run most of the components, such as YOLO, the ZED inference, the controller, and video streaming. Install Jetpack 4.4.x by using the Nvidia SDKmanager. If you are using the Auvidea J120 breakout board, you need to apply some kernel patches as described on the Auvidea homepages.
Install the ZED SDK and Python API from the ZED homepage.

> **Important:** you need to have **apsync** installed in order to have all drone communication set up correctly. Code and instructions can be found [here](https://github.com/mtbsteve/companion/blob/master/Nvidia_JTX2_JP44/Ubuntu/1_create_base_image_tx2_JP44.txt)

The Arducopter wiki describes how to connect the Jetson with the Pixhawk [here](http://ardupilot.org/dev/docs/companion-computer-nvidia-tx2.html) and how to configure Arducopter to communicate with the TX2.

> **Do not install the TX2 image file referenced in the Arducopter wiki since its outdated.**

apsync creates a WiFi access point with both SSID and password set as `ardupilot` on the TX2. Instead of using the bulky wifi antennas supplied with the TX2 development board, you may add a small WiFi antenna to your Jetson board, such as a [ Taoglas Limited FXP522.A.07.A.001 dual channel 3dBi](https://www.digikey.ca/product-detail/en/taoglas-limited/FXP522.A.07.A.001/931-1370-ND/5120270) antenna which is very small and can lay flat on one part of your drone's surface and also is powerful enough to be able to connect to Jetson module using WiFi within LOS.

Connect to this WiFi access point using a computer you can SSH to Jetson module from. Apsync creates an `apysync` username for Jetson and sets it as it's default login, asking you to set the password for this account during installation. It also sets the default IP address of the module to `10.0.1.128` static address. You can either use the IP address to SSH to the module or add `apsync 10.0.1.128` to your known hosts in `/etc/hosts` and use the hostname for SSH:
```bash
$ ssh apysync@10.0.1.128
```
Finally, set the TX2 to max power mode with `sudo nvpmodel -m 0` and then run `jetson_clocks`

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
You may use Solex as your groundstation along with SolexCC to start/stop the different nodes. 