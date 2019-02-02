## How to setup the Testbench

### Reference the Test Bench spreadsheet to see components.

### Topside
Topside consists of a computer and the router. The computer must have topside setup on it, as outlined in the environment setup docs (makes sure you follow the network setup instructions). 
**PLUG IN THE JOYSTICK FIRST THEN PLUG IN THE THROTTLE STICK**

### Router Setup
* Find the DHCP Reservations List
  * It will have a table with a list of MAC Addresses and ip’s
* Assign bottom side a static ip of 192.168.1.111
* Assign topside a static ip of 192.168.1.100

### Bottomside
The rest of the components in the test bench make up bottomside.
* Flash the Ubuntu MATE iso file onto the raspberry pi using a tool such as etcher if not done already
* Make sure that RPI.GPIO is installed (sudo apt-get install RPI.GPIO)
* Follow the enivronment setup docs to setup the pis with ROS (located on the next page) if not done already
* Make the following connections with ethernet cords
  * Connect both or one pi’s to the switch
  * Connect the switch to the router
  * Connect the router to your computer
* Test the Connections (make sure you’ve selected the correct internet connection on both computers and you’ve ran network and ssh setup script)
  * Once you’ve ran setup scripts, make sure you open a new terminal
  * Open a terminal on your raspberry pi
    * Ping master from the raspberry pi
      * If your network and cables are setup correctly, you should get a response
  * Open a terminal on your topside computer
    * Ping bottom side from the computer
      * If your network and cables are setup correctly, you should get a response
    * Ssh [user]@[hostname]
      * Ex. ssh pi@bottomside
    * Network Debug Steps
      * “cat ~/.bashrc
        * You should see:
          * export ROS_MASTER_URI=http://master:11311
          * export ROS_HOSTNAME=bottomside
      * “cat /etc/hosts”
        * You should see the following lines
          * 192.168.1.100 master
          * 192.168.1.111 bottomside
          * 192.168.1.101 control
* Plugin the thruster test platform into the testbench using the mini Anderson power pole connectors
  * If you hear the ESC boot up sound, the thrusters have power
* Plugin the Arduino Nano from the thruster test platform into the raspberry pi
  * If you see a LED turn on, the Arduino is connected
  * Run the command “ls /dev | grep usb” in terminal, you should have a result
  * While bottom side is running, you should see a flashing light
  * Debug Steps if ROS doesn’t recognize it
    * Confirm that ROS is looking for the same device that is listed in the /dev folder
    * Dmsg --follow
      * Plug and unplug the Arduino, you should have messages logged

# Bottomside Raspberry Pi Setup
### On main development OS (Ubuntu MATE)
  * In terminal run
    * sudo apt-get update
    * sudo apt-get upgrade
  * Download and Install ROS
    * http://wiki.ros.org/kinetic/Installation/Ubuntu
    * Make sure to do the desktop-full install
  * **Download Google Chrome** from Firefox and install the **.deb** file
  * **Install git**
    * sudo apt-get update
    * sudo apt-get install git
* **Setup Network**
  * Sudo apt-get install traceroute
  * Press the Ethernet Symbol in the top right corner, and click edit connections
  * Add a new connection 
    * Choose the Ethernet Connection Type
    * Name the Connection “Robotics Ethernet Connection”
    * Go to Ipv4 Settings Tab
    * Change the method to Manual
    * Add a new address
      * Set Address to 192.168.1.100 if topside, if bottom side set address to 192.168.1.111 
      * Set Netmask to 24
      * Set Gateway to 192.168.1.1
      * Set DNS Servers to “127.0.1.1, 8.8.8.8, 192.168.1.1”
  * Add another connection
    * Choose the Ethernet Connection Type
    * Name the Connection “DHCP Ethernet Connection”
  * /etc/init.d/networking restart
  * Go into the Github Repository
  * Navigate to the scripts folder (cd scripts)
  * sudo apt-get install openssh-server
  * Run the following scripts (Just type in the command)
    * ./setupROSNetwork.sh
      * If it says your IP does not match a rovotics designated static IP, try pressing your ethernet icon on the top right corner of the screen, and pressing Robotics Ethernet Connection to make sure your on the right IP and rerun the script
    * ./sshSetup.sh
      * When it asks you for a file to save key, just press enter
      * When it asks you for a passphrase, leave it empty (press enter)
  * Sudo apt-get install sensehat
  * In the ros_workspace run “rosdep install --from-paths src --ignore-src”
  * Sudo apt-get update
  * Sudo reboot
* **Debug**
  * If any of the commands dont work, try a sudo apt-get update or sudo apt update and try again
* **Router Settings** 
  * To assign a new ip address for a device, go into the router settings, go to LAN Setup, and add the MAC Address of your device and the IP you want to assign it. This eliminates the need for static IP addresses on the device.
    * Assign bottom side a static ip of 192.168.1.111
    * Assign topside a static ip of 192.168.1.100

