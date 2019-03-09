Update Ubuntu: `sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade`

Clone the repository: `git clone https://github.com/IntelRealSense/librealsense/`

Navigate to the folder: `cd librealsense`

Install the core packages to build: 

`sudo apt-get install git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev`

`sudo apt-get install libglfw3-dev`

Install permission scripts
```
sudo cp config/99-realsense-libusb.rules /etc/udev/rules.d/ 
sudo udevadm control --reload-rules && udevadm trigger 
```

Make build folder: `mkdir build && cd build`

Make: `cmake ../`

Setup swap partitions for install
```
sudo dd if=/dev/zero of=/swapfile bs=64M count=16
sudo mkswap /swapfile
sudo swapon /swapfile
```

Recompile and install binaries: `sudo make uninstall && make clean && make && sudo make install`

After compiling, remove swap partitions
```
sudo swapoff /swapfile
sudo rm /swapfile
```