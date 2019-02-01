Run the following commands to clone the git repository, submodules, and install packages
```
cd
mkdir Github && cd Github
git clone https://github.com/JHSRobo/ROSBasic
git submodule update --init
cd ROSBasic/ros_workspace/src/copilot-page/src && npm i
cd ~/Github/ROSBasic/ros_workspace
rosdep install --from-paths src --ignore-src --rosdistro kinetic -y
```