Run the following commands to clone the git repository, submodules, and install packages

`cd` Move into home directory

`mkdir Github && cd Github` Make folder `Github` and move into it

`git clone https://github.com/JHSRobo/ROSBasic` Clones the repository (git must be installed)

`cd ROSBasic` Navigates into the repository

`git submodule update --init` Initializes git submodules

`cd ros_workspace/src/copilot-page/src && npm i` Installs packages for copilot page

`cd ~/Github/ROSBasic/ros_workspace` Moves into ROS workspace folder

`rosdep install --from-paths src --ignore-src --rosdistro kinetic -y` Installs ROS packages (ensure ROS is installed)

`catkin_make` Compiles and makes files

`source devel/setup.bash` Sources commands for local ROS packages

You're now ready to run the repository!