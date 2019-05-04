Required Packages:
* [Install ROS](http://wiki.ros.org/kinetic/Installation/Ubuntu)
* `sudo apt-get install chromium-browser`
* Install Nodejs
  * `sudo apt-get update`
  * `wget -qO- https://deb.nodesource.com/setup_10.x | sudo -E bash -`
  * `sudo apt-get install -y nodejs`
* Install Angular CLI
  * `sudo npm i -g @angular/cli`
* Install Realsense SDK
 ```
sudo apt-key adv --keyserver keys.gnupg.net --recv-key C8B3A55A6F3EFCDE || sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key C8B3A55A6F3EFCDE
sudo add-apt-repository "deb http://realsense-hw-public.s3.amazonaws.com/Debian/apt-repo xenial main" -u
sudo apt-get install librealsense2-dkms
sudo apt-get install librealsense2-utils
sudo apt-get install librealsense2-dev
sudo apt-get install librealsense2-dbg
```
* CV2
`sudo apt-get install python-pip` if pip isn't installed
`pip install imutils`
`pip install numpy`