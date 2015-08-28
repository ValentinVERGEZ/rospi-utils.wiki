Installation
============
Required packages
-----------------
* WiringPi
* Wit.Ai daemon

Intall
-------------
    cd catkin_ws/src/
    git clone https://github.com/ValentinVERGEZ/vve_rospi_utils.git
    cd vve_rospi_utils/
    cd ../../ (catkin_ws)
    catkin_make


First Start
===========
* roscore
* Make sure to have a correct wiring [Wiring](https://github.com/ValentinVERGEZ/rospi-utils/wiki/Wiring)
* roslaunch vve_rospi_utils rpi_all.launch (source catkin_ws/devel/setup.bash possibly needed before)
* Click on push button in order to start remote vocal recognition. Red = recording, Yellow = Sending datas, Blinking blue = Idle
You can choose a user identity with the DipSwitch.
The two red leds should respond to "Allumer/Éteindre LED droite/gauche" requests.