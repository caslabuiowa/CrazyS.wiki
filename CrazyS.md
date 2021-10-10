CrazyS GitHub page: https://github.com/gsilano/CrazyS

**1. Install python catkin tools**

`sudo apt install python3-catkin-tools`

**2. Install CrazyS packages**

`mkdir -p ~/catkin_ws/src`

`cd ~/catkin_ws/src`

`catkin_init_workspace `        # initialize your catkin workspace

c`d ~/catkin_ws/`

`catkin init`

`cd ~/catkin_ws/src`

Downloading CrazyS from CAS lab Github page. Because some files got revised.

`git clone -b dev/ros-melodic https://github.com/caslabuiowa/CrazyS.git`

`git clone -b med18_gazebo9 https://github.com/gsilano/mav_comm.git`

`cd ~/catkin_ws`

`rosdep update`

`catkin build`

`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`
