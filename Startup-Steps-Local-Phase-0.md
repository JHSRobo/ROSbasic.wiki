How to launch software for [phase 1](https://docs.google.com/spreadsheets/d/1zWIL9xT_EYD8VwoOLA7ZvZ-FVyG5JmAyb-hR9EfcIUY/edit#gid=0). This guide assumes you're starting from the repository root. You will likely have the network problem outlined in the bottom

### 1. Ensure you've made your workspace

`cd ros_workspace` Navigate to the ROS workspace

`catkin_make` Compile/Make Files

`source devel/setup.bash` Source your commands for the workspace

### 2. Launch Files

`roslaunch launch_files topside.launch` Launch topside software

### Note: If you get an error such as couldn't ping master, then go through the following steps.

`sudo nano /etc/hosts` This will open your hosts files. Essentially, this file holds a list of ips along with associated names

In this file, you should see something that says `192.168.1.100 master`. Change this line so it says `127.0.0.1 master` and press `ctrl x` and `y` to save the file. 