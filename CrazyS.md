CrazyS GitHub page: https://github.com/gsilano/CrazyS

The following CrazyS instruction is based on Ubuntu 20.04. Please check your system version before starting following steps.

If you have older Ubuntu, please go to https://github.com/gsilano/CrazyS to find your corresponding system version.

**1. Install python catkin tools**

`sudo apt install python3-catkin-tools`

**2. Install CrazyS packages**

`mkdir -p ~/catkin_ws/src`

`cd ~/catkin_ws/src`

`catkin_init_workspace `        # initialize your catkin workspace

`cd ~/catkin_ws/`

`catkin init`

`cd ~/catkin_ws/src`

Downloading CrazyS from CAS lab Github page.

`git clone -b dev/ros-melodic https://github.com/caslabuiowa/CrazyS.git`

`git clone -b med18_gazebo9 https://github.com/gsilano/mav_comm.git`

`cd ~/catkin_ws`

`rosdep update`

`catkin build`

`echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`

`source ~/.bashrc`
