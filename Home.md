Installation of NanoPi M4 for Allskycamera
=================================

Setup of SD Card:
----------------------

Since the memory consumption during the recompilation of the required OpenCV Package is significant (about 16GB) 
a 64GB SD Card is recommended as root file system. 
Unfortunately the eMMC module is prone to corruption and is difficult to backup, so we stick with a large SD Card.
We use Win32 Disk Imager to write the image file for the NanoPi M4. We use the FriendlyDesktop image based on 
Ubuntu 18.04 64bit: rk3399-sd-friendlydesktop-bionic-4.4-arm64-YYYYMMDD.img.zip downloaded from
http://download.friendlyarm.com/NanoPiM4

We have to resize the Partition since the image file is only 8GB. For this we use GParted and resize the partition
to the full size of the SD Card.

Then we can insert the SD Card into the NanoPi M4 SD Card slot and reboot

Configure the System with npi-config:
-----------------------------------------------
(see http://wiki.friendlyarm.com/wiki/index.php/NanoPi_M4#Configure_System_with_npi-config)

After the reboot start npi-config with `sudo npi-config`
	a.) select option 5 "Interfacing Options" and enable SSH server
	b.) select option 2 "Hostname" and change hostname to AllSkyCam
	c.) select option 4 "Localisation Options" and select all suboptions subsequently to add the "de" locales
Then login into the server via `ssh pi@allskycam`
The root account has the password "fa" => change it to a more secure password via `sudo passwd root`

Rename the default user "pi" to "\<new-user>":
--------------------------------------------------
exit the ssh session
re-login with 
`ssh root@allskycam`
kill all processes with 
`killall --user pi`
check if there are still running processes under pi with 
`ps -au pi` 
should just show the ps processes
the do 
`usermod -l <new-user> pi`
`usermod -m -d /home/<new-user> <new-user>`
`groupmod -n <new-user> pi`
`passwd <new-user>`
exit and relogin with new user 
`ssh <new-user>@allskycam`
if the login works disable the root account by locking the password 
`sudo passwd -l root`

Set internal time server as reference:
----------------------------------------------
edit  ***/etc/default/ntpdate***
and change

    NTPDATE_USE_NTP_CONF=yes

to 

    NTPDATE_USE_NTP_CONF=no
        
Add additional line 

    NTPSERVERS="time.minixint.at

before 

    NTPSERVERS="ntp.ubuntu.com
    
Finally the system clock needs to be resynched:

`sudo systemctl daemon-reload`
`sudo timedatectl set-ntp off`
`sudo timedatectl set-ntp on`
`sudo hwclock -w`

And then check the system- and hw-clock settings with

`sudo timedatectl status`

Add Swap Space:
---------------------

Since we run into memory problems during compilation of opencv later we add a swap space according to the
tutorial under: https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

Update to the most recent packages:
---------------------------------------------

`sudo apt-get update`
`sudo apt-get upgrade`

Get the WiringPi Package:
---------------------------------

Follow the outline under http://wiki.friendlyarm.com/wiki/index.php/NanoPi_M4#WiringPi_and_Python_Wrapper

`wget http://112.124.9.243:8888/wiringpi/friendlyelec-rk3399/wiringpi-v2.44-friendlyelec-rk3399.deb`
`sudo dpkg -i  wiringpi-v2.44-friendlyelec-rk3399.deb`

test it with

`gpio readall`

Install the Python 3 bindings too

`sudo apt install git python-dev python-setuptools python3-dev python3-setuptools swig`
`wget https://pypi.io/packages/source/s/setuptools/setuptools-33.1.1.zip`
`unzip setuptools-33.1.1.zip`
`cd setuptools-33.1.1`
`sudo python3 setup.py installs`
`wget http://112.124.9.243:8888/wiringpi/friendlyelec-rk3399/wiringpi-2.44.4-py3.6-linux-aarch64.egg`
`sudo easy_install wiringpi-2.44.4-py3.6-linux-aarch64.egg`

Allow access to GPIO without root rights:
---------------------------------------------------

Taken and modified from http://www.netzmafia.de/skripten/hardware/RasPi/RasPi_GPIO_Shell.html

We first generate a new group gpio
`sudo addgroup --gid 123 gpio`
`sudo usermod -a -G gpio <new-user>`

we generate a new file ***/etc/udev/rules.d/80-gpio-noroot.rules***

`sudo nano /etc/udev/rules.d/80-gpio-noroot.rules`

with the following content

    #/etc/udev/rules.d/80-gpio-noroot.rules
    # Access GPIO without root-rights
    #
    # change group
    SUBSYSTEM=="gpio", RUN+="/bin/chown -R root.gpio /sys/class/gpio"
    SUBSYSTEM=="gpio", RUN+="/bin/chown -R root.gpio /sys/devices/platform/pinctrl/gpio"
    # set sticky-bit
    SUBSYSTEM=="gpio", RUN+="/bin/chmod g+s /sys/class/gpio"
    SUBSYSTEM=="gpio", RUN+="/bin/chmod g+s /sys/devices/platform/pinctrl/gpio"
    # set access rights
    SUBSYSTEM=="gpio", RUN+="/bin/chmod -R ug+rw /sys/class/gpio"
    SUBSYSTEM=="gpio", RUN+="/bin/chmod -R ug+rw /sys/devices/platform/pinctrl/gpio
    
now we have to update the udev definitions via

`sudo service udev restart`
`sudo udevadm trigger --subsystem-match=gpio`

and test if it is working

`echo "33" > /sys/class/gpio/export`
`echo "out" > /sys/class/gpio/gpio33/direction`

now with 

`gpio readall`

we should have OUT Mode at GPIO 33

then we set the GPIO back to the original setting with

`echo "in" > /sys/class/gpio/gpio33/direction`
`echo "33" > /sys/class/gpio/unexport`

Pinout of GPIO Pins for the NanoPi M4:
-------------------------------------------------

Taken from [Forum Entry](ttps://forum.armbian.com/topic/7511-nanopi-m4/?page=4):
The correct formula for the port number is (32p + 8q + r) , where p, q, r are from the pin name  GPIOp_qr.  q is ABCD corresponding to 0123.
For example, pin# 8, GPIO4_C1, port number = (32x4 + 8x2 + 1) = 145. 

We currently use two GPIO Pins:

Pin GPIO1_A0: Input Pin for the DHT-22 Sensor protocol. The above equation yields thus Port#32
Pin GPIO1_A1: Output Pin switching on the Dew-Heater Step-Up converter. The above equation yields Port#33

Configuration sequence to switch Dew-Heater:
Switch on: 
`echo "33" > /sys/class/gpio/export`
`echo "out" > /sys/class/gpio/gpio33/direction`
`echo "1" > /sys/class/gpio/gpio33/value`
Switch off: 
`echo "0" > /sys/class/gpio/gpio33/value`
`echo "33" > /sys/class/gpio/unexport`

Pin GPIO1_A3: Output Pin switching the Power of the USB3.0 Port of the ZWO ASI178MC camera. Needed to boot camera after NanoPi M4 bootup (ensures loading of correct driver). The above equation yields Port#35

Configuration sequence to switch ASI178MC camera:
Switch on: 
`echo "35" > /sys/class/gpio/export`
`echo "out" > /sys/class/gpio/gpio35/direction`
`echo "1" > /sys/class/gpio/gpio35/value`
Switch off: 
`echo "0" > /sys/class/gpio/gpio35/value`
`echo "35" > /sys/class/gpio/unexport`


Get I2C adresses of connected hardware:
---------------------------------------------------

To find out the correct I2C address of the AdaFruit HAT and the IR thermometer we do I2C debugging with and without connected Hardware.
The NanoPi M4 has three I2C buses (0 to 2) which are wired at the 40-pin header on the board (there are three other buses namely #4/#7 and #9 but they are not wired out and #9 is even crashing the whole NanoPI when probing with i2cdetect)
Without any hardware connected to the NanoHAT bus we run the command 
`sudo i2cdetect -y <bus>` with < bus >=0,1,2 
I2C addresses which is hardware which is supported by dedicated drivers.
These addresses are 0x1B,0x40 and 0x41 (bus0), 0x10,0x1a,0x36 (bus1) and 0x10, 0x36 (bus2).
When connecting the NanoHAT we find no additional addresses on bus0 and bus1 but the additional addresses 0x50,0x60 and 0x70 on bus2. The 0x50 address is most probably the AT24LC32 EEPROM bus, which is (according to it's datasheet on p. 5) 1010 < A2 > < A1 > < A0 >, with A2, A1 and A0 low (according to the NanoHAT Motor Schematic), which is in turn 1010000 => 0x50. Based on the documentation of the NanoHAT (see [Link](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/stacking-hats)) the default I2C address is **0x60** if the on board jumpers are left undisturbed and thus we take this address for further tests. The remaining address 0x70 is the "all call" address for the controller chip on the HAT, regardless of the address jumper settings. When using stacked hats would come in handy.
When connecting the IR thermometer GY-906, only one additional I2C address is showing up on bus2, namely **0x5A**. This is consistent with the GY-906 board documentation.
When connecting the INA219 DC Current monitor, the I2C address **0x40** is showing up on bus2. This is consistent with the INA219 datasheet when the jumpers A0 and A1 are left open.

Update USB IDs and show USB tree:
--------------------------------------------

To prevent problems with very short exposures (during daylight) of the unbuffered images of the ZWO ASI camera, we need to check if the camera is really running on USB3.0 mode. In USB2.0 or slower mode the camera is working but exposures shorter than about 200 \mu s are always experiencing about this exposure and will thus have always the same intensity histogram.
Therefore we first list the usb devices with

`lsusb -t`

which returns a tree view of the attached and running USB devices. We need to check if the camera (vendor ID: 03c3, Device ID: 178a) is registered under an USB 2.0 (Vendor ID: 1d6b, DeviceID: 0002, speed: 480M) or an USB 3.0(Vendor ID: 1d6b, DeviceID: 0003, speed: 5000M) root hub.

We can list the details of the USB interface of the camera by running

`lsusb -v -s <bus#>:<device#>`

 with \< bus# > being the number of the bus of the USB 3.0 root hub and \< device# > being the number of the device  shown with the camera ID.

To ensure that the Vendor and Device ID of ZWO is identified we update the /var/lib/usbutils/usb.ids library with the command

`sudo update-usbids`

or add the entries for the Vendor and Device ID into the file directly.

 With the tool uhubctl one can power cyle the USB hubs to force re-registering USB devices, to programmatically fix issues with the USB speed. The tool resides on [GitHub](https://github.com/mvp/uhubctl).
 
 We download the source code and compile it
 
 `cd ~/Documents`
 `git clone https://github.com/mvp/uhubctl`
  `cd uhubctl`
  `make`
  `sudo make install`
  
  To power cyle e.g. the ASI camera connected to Port 2 of the USB3.0 hub 4-1 we run
  
  `sudo uhubctl -a 2 -R -l 4-1 -p 2`
  
  where -a 2 means cyle -R means re-registering the USB device -l denotes the USB3.0 hub and -p the port number the camera is connected to.
  

Install TightVNC Server:
------------------------------

See tutorial: 'https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04'

Run
`sudo apt install tightvncserver`
Run 
`vncserver`
and enter password required for desktop access
Run 
`vncserver -kill :1`

edit ***~/.vnc/xstartup file*** and replace 
`#x-window-manager &`
with
`startlxde &`
then run
`touch ~/.Xresources`
add the lines 

    xterm*Background:black
    xterm*Background:white
    
to the file ***~/.Xresources***

restart the VNC server with 

`vncserver`

To run the server as system service follow Step 4 in the Tutorial

Now we can access the NanoPi Desktop environment with TightVNC

Start X11VNC as automatic inetd service to enable Qtk based application display (e.g. Spyder3 not working with TightVNC)
------------------------------------------

See tutorial: https://ubuntuforums.org/showthread.php?t=363236

`sudo apt-get install x11vnc`
`ps wwaux | grep auth`

This command should output something like this:

>	root      3838 10.1  1.7  13308  8840 tty7     Ss+  15:35   2:14 /usr/bin/X -br -nolisten tcp :0 vt7 -auth /var/run/xauth/A:0-LliKdB
>	\<new-user>      5156  0.0  0.1   2800   752 pts/0    R+   15:57   0:00 grep auth

`sudo nano /etc/xinetd.d/x11vnc`

enter this into the new file:

    # default: on
    # description: x11vnc service.
    
    service x11vnc
    {
             type            = UNLISTED
             port            = 5900
             socket_type     = stream
             protocol        = tcp
             wait            = no
             user            = root
             server          = /usr/bin/x11vnc
             server_args     = -inetd -oa /var/log/x11vnc.log -display :0 -auth /var/run/lightdm/root/:0 -bg -rfbport 5900 -many -rfbauth  /home/rainer/.x11vnc/passwd -geometry 1600x900
             disable         = no
     }

To apply dedicated resolution the geometry parameter needs to be added to the server-args line in the inetd configuration, see https://unix.stackexchange.com/questions/317053/x11vnc-change-resolution

`restart xinetd`
`sudo /etc/init.d/xinetd restart`

set the resolution of the desktop via LXRandr

`sudo ~/.config/autostart/xinetd.service`

replace the 
`--auto option` with `--mode 1600x900`

Now you can connect to display :0 from another machine by using a VNC client.

Install ZWO ASI SDK:
---------------------------

enter Documents directors 
`cd ~/Documents`
`mkdir zwoasi`
`cd zwoasi`
Download SDK from website with
`wget 'https://astronomy-imaging-camera.com/software/ASI_linux_mac_SDK_V1.14.0715.tar.bz2'`
`tar jxvf ASI_linux_mac_SDK_V1.14.0715.tar.bz2`
`cd lib`
allow access to ASI camera for non-root users
`sudo install -m 644 asi.rules /lib/udev/rules.d/80-asi.rules`
`sudo install -m 664 armv8/libASICamera2.so.1.14.0715 /usr/lib/`
`sudo ln -s /usr/lib/libASICamera2.so.1.14.0715 /usr/lib/libASICamera2.so`
`cd ../include`
`sudo install -m 644 ASICamera2.h /usr/include/`
Check if access is working by running
`cat /sys/module/usbcore/parameters/usbfs_memory_mb`
It should result in 
> 200

Finally we get the python bindings for the ZWO ASI SDK
`git clone https://github.com/stevemarple/python-zwoasi.git`
`cd python-zwoasi`
`python3 setup.py install --user`

Install EXIFtool:
--------------------

Exiftool is one of the few tools which allows reading, modifying and writing of EXIF metadata for jpg, png and tiff files.

We install it from an ubuntu package with

`sudo apt install libimage-exiftool-perl`

To enable some non standard EXIF tags (e.g. for gain settings of the camera) we have to define them in a separate configuration file ***.ExifTool_config*** in the home directory of the user \<user> with the following content:

    # NOTE: All tag names used in the following tables are case sensitive.
    
    # The %Image::ExifTool::UserDefined hash defines new tags to be added
    # to existing tables.
    %Image::ExifTool::UserDefined = (
        # All EXIF tags are added to the Main table, and WriteGroup is used to
        # specify where the tag is written (default is ExifIFD if not specified):
        'Image::ExifTool::Exif::Main' => {
            0xd000 => {
                Name => 'AutoExpMaxExpMS',
                Writable => 'int16u',
            },
            0xd001 => {
                Name => 'AutoExpMaxGain',
                Writable => 'int16u',
            },
            0xd002 => {
                Name => 'AutoExpTargetBrightness',
                Writable => 'int16u',
            },
            0xd003 => {
                Name => 'BandWidth',
                Writable => 'int16u',
            },
            0xd004 => {
                Name => 'Flip',
                Writable => 'int16u',
            },
            0xd005 => {
                Name => 'Gain',
                Writable => 'int16u',
            },
            0xd006 => {
                Name => 'HardwareBin',
                Writable => 'int8u',
            },
            0xd007 => {
                Name => 'HighSpeedMode',
                Writable => 'int8u',
            },
            0xd008 => {
                Name => 'MonoBin',
                Writable => 'int8u',
            },
            0xd009 => {
                Name => 'Offset',
                Writable => 'int16u',
            },
            0xd010 => {
                Name => 'ChipTemperature',
                Writable => 'rational64s',
            },
            0xd011 => {
                Name => 'WB_B',
                Writable => 'int16u',
            },
            0xd012 => {
                Name => 'WB_R',
                Writable => 'int16u',
            },
            0xd013 => {
                Name => 'Focus',
                Writable => 'rational64u',
            },
            0xd014 => {
                Name => 'ImageMean',
                Writable => 'rational64u',
            },
            0xd015 => {
                Name => 'ImageStdDev',
                Writable => 'rational64u',
            },
        },
    );
    
    #------------------------------------------------------------------------------
    1;  #end

Install OpenCV:
--------------------

Since the packaged opencv is outdated we compile the whole package from the most recent release 4.0

We follow the instructions under https://docs.opencv.org/4.0.0/d7/d9f/tutorial_linux_install.html

`sudo apt-get install build-essential gfortran`
`sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev libhdf5-dev qt5-default`
`sudo apt-get install python-dev python3-pip python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libdc1394-22-dev libavresample-dev`
`sudo apt-get install libatlas-base-dev liblapack-dev liblapacke-dev libblas-dev libopenblas-dev libeigen3-dev`
`sudo -H pip3 install numpy scipy`
`cd ~/Documents`
You should NOT mix releases (e.g. zipped source packages) with git cloned contrib's. This causes trouble during compilation.
So we clone both the opencv and the opencv_contrib repositories.
`git clone https://github.com/opencv/opencv.git`
`git clone https://github.com/opencv/opencv_contrib.git`
`cd opencv`
`mkdir build`
`cd build`
`cmake -D WITH_VTK=OFF -D BUILD_JAVA=OFF -D BUILD_JASPER=ON -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local -D OPENCV_EXTRA_MODULES_PATH=~/Documents/opencv_contrib/modules -DPYTHON_DEFAULT_EXECUTABLE=$(which python3) ..`
`make -j4`
install the opencv library with
`sudo make install`

Run core tests (takes some time):
`cd ~/Documents/opencv/build`
`git clone https://github.com/opencv/opencv_extra.git`
`export OPENCV_TEST_DATA_PATH=/home/rainer/Documents/opencv/build/opencv_extra/testdata`
`./bin/opencv_test_core`

There are multiple other tests if opencv was installed with the extra modules. All of these tests should start with 
`./bin/opencv_test_<module name>`

Install SEP for Python ([Python library for Source Extraction and Photometry](https://sep.readthedocs.io/en/v1.0.x/index.html)):
------------------------------------------------------------------------------------------------


* spatially variable background and noise estimation
* source extraction, with on-the-fly convolution and source deblending
* circular and elliptical aperture photometry
* The fitsio package is added to enable checking the installation out with the [tutorial](https://sep.readthedocs.io/en/v1.0.x/tutorial.html) and the cython package is needed for the fitsio package.
* To get the tutorial Jupyter notebook the source can be cloned with GIT. The notebook is then under docs/tutorial.ipynb

To install SEP for Python 3 via 
`pip3 install cython`
`pip3 install --no-deps sep fitsio`

Install ephem for Python:
--------------------------------

To calculate dusk, dawn, rise, set and transit times we use the Python astronomy package ephem.
To install Ephem for Python 3 via 
`pip3 install ephem`

Install MetPy for Meteorological (e.g. Dew Point) calculations:
-----------------------------------------------------------------------------

`pip3 install metpy`

Install astropy for FITS file handling:
-----------------------------------------------------------------------------

`pip3 install astropy astroplan`

Install Colour - Science and Colour - HDRI to enable the generation of HDR images
----------------------------------------------------------------------------

`pip3 install colour-science colour-hdri`

Install tzlocal and apscheduler to get local timezone names for mean local time calculation and schedule the image capture for analemma
-------------------------------------------------------------------------------------------------

`pip3 install tzlocal apscheduler`

Install Flask packages for Streaming Video from AllSkyCamera to Webpage
---------------------------------------------------------------------------------------------

`pip3 install flask`

Install Packages for Image Postprocessing and finding constellations
------------------------------------------------------------------------------------

`sudo apt install libxslt-dev libxml2-dev`
`sudo pip3 install sklearn`

Install Spyder as Python3 IDE and enable spyder-kernels for acessing a remote kernel through Spyder3:
---------------------------------------------------------------------------------------------------------------------------------

`sudo apt-get install spyder`
`sudo apt-get install python3-matplotlib`
`pip3 install spyder-kernels`
`sudo apt-get install jupyter`

Install paramiko and local python packages required for static code checking on Windows machine

Fire up anaconda prompt and the run

`conda install -c anaconda paramiko`
`conda install -c anaconda ephem`
`conda install -c conda-forge opencv`

Start ipython kernel for remote access: (taken from tutorial under http://docs.spyder-ide.org/ipythonconsole.html#connect-to-an-external-kernel):

run 
`python -m spyder_kernels.console&`

copy the json file to local directory (e.g. 

>>C:\Users\<user>\AppData\Roaming\jupyter\runtime)

, whose name is shown after start of ipython kernel. 

The file position can be found via 
`jupyter --runtime-dir`

Connect to this file from the local Spyder application via console->connect to existing kernel

Install Samba to remotely access the python scripts:
----------------------------------------------------------------

`sudo apt-get update`
`sudo apt-get install samba samba-common-bin`
`sudo nano /etc/samba/smb.conf`

Change following lines in smb.conf file:

    wins support = yes
    
    [homes]
    
    browsable = yes
    read only = no
    create mask = 0777
    directory mask = 0777
	
Generate new samba user

`sudo smbpasswd -a <new-user>`

Restart samba server

`sudo service smbd restart`

Now one can access the files in Home directory via 

> \\allskycam\<userhome>

share and open the remote scripts in the Spyder IDE

Start Jupyter Notebook environment to test python script commands:
--------------------------------------------------------------------------------------

To prepare the jupyter notebook environment for server operation please check out the description of the setup of the jupyter_notebook_config.py file under [Link](https://jupyter-notebook.readthedocs.io/en/stable/public_server.html). There you find how to generate the .py config file, how to define a login-password and how to make the server public to the intranet.

For automatic startup at boot time, edit ***/etc/rc.local*** on allskycam and insert

    su <new-user> -c "jupyter notebook --config=/home/<new-user>/.jupyter/jupyter_notebook_config.py --no-browser --notebook-dir=/home/<new-user>/Documents/AllSkyCam/AllSkyCapture/ --port=8888" &

On the local Windows 10 machine you then can access the notebooks by

opening the browser locally and browse to

`allskycam:8888`

to get to the Jupyter Notebook Framework.

Install CodeLite as C++ IDE:
----------------------------------

`sudo apt-key adv --fetch-keys http://repos.codelite.org/CodeLite.asc`
`sudo apt-add-repository 'deb https://repos.codelite.org/ubuntu/ bionic universe'`
`sudo apt-get update`
`sudo apt-get install codelite`

Start codelite and go through the Setup Wizard to detect the available compilers on the system. You can run this step later with Help->Run the Setup Wizard...

DHT22 Sensor Readout Executable:
--------------------------------------------

The Readout of the DHT22 sensor is then done with the code found under
http://www.uugear.com/portfolio/read-dht1122-temperature-humidity-sensor-from-raspberry-pi/

This code has been imported into a codelite Workspace in the Folder DHT. We use C++ instead of Python due to the timing critical protocol of the DHT22.
To build the code correctly the additional libraries wiringPi, crypt, pthread and rt are needed.
The build executable needs to be run with 
`sudo ./DHT`

NanoHAT Motordriver (not used, since power mgmt. is better for the AdaFruit HAT, see next section):
-----------------------------------------------------------------

Connection schematic for stepper motors see Image http://wiki.friendlyarm.com/wiki/index.php/File:NanoHat_Motor-02.jpg on http://wiki.friendlyarm.com/wiki/index.php/NanoHat_Motor#Install_NanoHAT-Motor-Python-Library
The HAT gets powered through a 12V PoE+ Power Splitter which is connected to the Power clamps.
The connection labeling of the Stepper Motor (see https://www.amazon.de/dp/B0777JN7JV/ref=twister_B077HRCKBQ?_encoding=UTF8&psc=1)
is Black (A+), Green (A-), Red (B+), Blue (B-) and thus we have to connect A+/A- to STEPPER1 A1/A2  and B+/B- to STEPPER1 B1/B2. STEPPER2 and the SERVO connectors stay unconnected.

We install the NanoHat supplied software to control the NanoHAT board (see http://wiki.friendlyarm.com/wiki/index.php/NanoHat_Motor)

`sudo apt-get install python-smbus`
`cd ~/Documents`
`git clone https://github.com/friendlyarm/NanoHAT-Motor-Python-Library`
`cd NanoHAT-Motor-Python-Library`

This library has not been updated yet for the NanoHAT M4. The supported devices are either using I2C bus 0 or bus 1 and thus we have to modify the library before installing.
We have to add just one line in the python library file in ***~/Documents/NanoHAT-Motor-Python-Library/FriendlyELEC_NanoHatMotor/FriendlyELEC_I2C.py***.
As mentioned above the library assumes either I2C bus 0 or I2C bus 1 for the NanoHAT communication. 
We make just a quick fix of this problem in the function "getPiI2CBusNumber()" by commenting line 34 "return 1 if FriendlyELEC_I2C.getPiRevision() \> 1 else 0" and adding "return 2" 
in the next line. This fix breaks the autodetection of the NanoPI, but we are using anyway just the NanoPi M4 here.
 With this changes we finally can install the modified library with
 
`cd ~/Documents/NanoHAT-Motor-Python-Library/`
`sudo python setup.py install`
  
 After hooking up the Stepper-Motor to the STEPPER1 block (see topmost comment in this section) and the Power supply we can test the Stepper Motor with
 
`cd examples`
`sudo python StepperTest.py 1`

 Please note that for this test the power supply should at least provide 3-4 Amps to ensure that the NanoPi M4 is still properly supplied with 5V, since the test is drawing a lot of power.

AdaFruit DC/Stepper Motor HAT:
------------------------------------------


The connection labeling of the Stepper Motor (see https://www.amazon.de/dp/B0777JN7JV/ref=twister_B077HRCKBQ?_encoding=UTF8&psc=1) is Black (A+), Green (A-), Red (B+), Blue (B-) and thus we have to connect A+/A- to M1 Left/Right and B+/B- to M2 Right/Left. GND and the M3 and M4 clamps stay unconnected. We can check this cable assignment by using an oscilloscope as described in http://www.hteck.ca/motor/s-motor_wire/stepper-motor.html.

The AdaFruit Add-On Board for the Stepper Motor control is supported by the implementation of MotorKit Library (see https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/installing-software).
The implementation uses the python bindings of libgpiod and this library uses the /dev/gpiochipN character device for controlling the gpio. Unfortunately this device is not supported by the FriendlyARM supplied kernel which only works with the /sys/class/gpio character device. Fortunately there is a similiar hardware named NanoHat (see above section, the PWM chip PCA9685 and the motor drivers TB6612FNG are the same) which supports controlling motors as well. 
Thus we can use the NanoHat supplied software to control the AdaFruit board. Structurally there is a difference in the connection of the PWM Bus channels to the motor driver devices we have to correct for but first we install the library for further modification (see http://wiki.friendlyarm.com/wiki/index.php/NanoHat_Motor)

`sudo apt-get install python-smbus`
`cd ~/Documents`
`git clone https://github.com/friendlyarm/NanoHAT-Motor-Python-Library`
`cd NanoHAT-Motor-Python-Library`
 
 We now look at the schematics differences between the AdaFruit HAT and the NanoHAT:
 
 Besides the power concept (the NanoHat uses one single Power Supply of 12V, the AdaFruit HAT has 5V/3.3V Supply through the Pi Power connector and a separate 5-12V Power supply of the HAT) the only other main differences are the four servo motor ports inkluding supply lines of the NanoHAT vs. the single four terminal port on the AdaFruit HAT which supplies only four PWM channels without supply lines.
 The last and most important difference which has to be corrected in the NanoHAT library to make it usable for the AdaFruit HAT is the assignment of the sixteen PWM channels of the PCA9685 to the motor ports. We can see the following lookup table:
 
 PCA9685			AdaFruitHAT			NanoHAT
 PWM0				JP1 Pin 1			PWMB MBO/M1
 PWM1				JP1 Pin 2			BIN2 MBO/M1
 PWM2				PWMA MCO/M3			BIN1 MBO/M1
 PWM3				AIN2 MCO/M3			AIN1 MAO/M2
 PWM4				AIN1 MCO/M3			AIN2 MAO/M2
 PWM5				BIN1 MDO/M4			PWMA MAO/M2
 PWM6				BIN2 MDO/M4			PWM J2
 PWM7				PWMB MDO/M4			PWM J6
 PWM8				PWMA MAO/M1			PWM J7
 PWM9				AIN2 MAO/M1			PWM J8
 PWM10				AIN1 MAO/M1			PWMA MCO/M4
 PWM11				BIN1 MBO/M2			AIN2 MCO/M4
 PWM12				BIN2 MBO/M2			AIN1 MCO/M4
 PWM13				PWMB MBO/M2			BIN1 MDO/M3
 PWM14				JP1 Pin3			BIN2 MDO/M3
 PWM15				JP1 Pin4			PWMB MDO/M3

 which yields the following translation rules when changing the NanoHAT code to an AdaFruitHAT version:
 0->13
 1->12
 2->11
 3->10
 4->9
 5->8
 6->0
 7->1
 8->14
 9->15
 10->2
 11->3
 12->4
 13->5
 14->6
 15->7
 
 With this information we can change the two relevant sections in the python library file in ~/Documents/NanoHAT-Motor-Python-Library/FriendlyELEC_NanoHatMotor/FriendlyELEC_NanoHatMotor.py
 in two sections:
 
		num -= 1
		
		if (num == 0):
            self.PWMA = 13 #NanoHat:0
            self.AIN2 = 12 #NanoHat:1
            self.AIN1 = 11 #NanoHat:2
            self.PWMB = 8  #NanoHat:5
            self.BIN2 = 9  #NanoHat:4
            self.BIN1 = 10 #NanoHat:3
        elif (num == 1):
            self.PWMA = 7  #NanoHat:15
            self.AIN2 = 6  #NanoHat:14
            self.AIN1 = 5  #NanoHat:13
            self.PWMB = 2  #NanoHat:10
            self.BIN2 = 3  #NanoHat:11
            self.BIN1 = 4  #NanoHat:12
        else:
            raise NameError('NanoHat Stepper must be between 1 and 2 inclusive')
			
 and
 
		if (num == 0):
            pwm = 13    #8  NanoHAT:0
            in2 = 12    #9  NanoHAT:1
            in1 = 11    #10 NanoHAT:2
        elif (num == 1):
            pwm = 8     #13 NanoHAT:5
            in2 = 9     #12 NanoHAT:4
            in1 = 10    #11 NanoHAT:3
        elif (num == 2):
            pwm = 7     #2  NanoHAT:15
            in2 = 6     #3  NanoHAT:14
            in1 = 5     #4  NanoHAT:13
        elif (num == 3):
            pwm = 2     #7  NanoHAT:10
            in2 = 3     #6  NanoHAT:11
            in1 = 4     #5  NanoHAT:12
        else:
            raise NameError('NanoHat Motor must be between 1 and 4 inclusive')

 where the original variable assignments are given after the "NanoHAT" comment.
 Furthermore we need to fix some syntax issues in the same file to enable a flawless translation of the package into python3 code through the 2to3 tool. One fix is the exchange of all / operators working on the currentstep
 and MICROSTEPS variables by the integer floor division operator //, to prevent casting errors in the more strict python3 implementation. Finally an superflous ; character at a line end is removed as well. All these changes
 can be applied by the patch file ***FriendlyELEC_NanoHatMotor.patch*** by
 
`patch < FriendlyELEC_NanoHatMotor.patch`
 
 There is one final modification necessary for the NanoHAT library which is the change of the I2C port used by the Adafruit HAT. The relevant python file is ***FriendlyELEC_I2C.py*** where I2C bus number is determined from the board version, which is in turned extracted from the /proc/cpuinfo. However this routine is broken and thus we have to correct the return value of the getPiI2CBusNumber routine to 2 which is the I2C bus number for the Adafruit HAT on the NanoPI M4 (see above). This change can again be applied by the patch file ***FriendlyELEC_I2C.patch*** via
 
 `patch < FriendlyELEC_I2C.patch`
  
 To compile the library for python3 the package code has been converted with
 
`2to3-2.7 -w -f all -f ws_comma -f idioms FriendlyELEC_*.py`
	
 into python3 compliant code before generating the patches
 
If we use Stepper Motors (top section above) we have to use motor number 0 for a Stepper motor connected to the M1/M2 block and motor number 1 for a Stepper motor connected to the M3/M4 block.
 
 We now finally have to set the permissions on the I2C ports to rw for all users, since the adding of the user rainer to the group i2c is not sufficient (seems to be a bug). This is done by
 editing ***/lib/udev/rules.d/60-i2c-tools.rules*** and change the line in there it to

    SUBSYSTEM=="i2c-dev",KERNEL=="i2c-[0-9]*", GROUP="i2c", MODE="0666"

 Then we can run with 
 
`sudo python3 setup.py install`
	
 the installation of the python3 package.
 After hooking up the Stepper-Motor to the M1/M2 block (see topmost comment in this section) and the Power supply we can test the Stepper Motor with
 
`python3 Stepper.py 1`
`python3 Stepper.py -1`

 which does one motor step forward and one moter step backward respectively.
			
Document Viewer:
-----------------------

`sudo apt-get install evince`

KStars and INDI:
---------------------

`sudo apt-get install kstars`
`sudo apt-add-repository ppa:mutlaqja/ppa`
`sudo apt-get update`
`sudo apt-get install indi-full gsc`

we can now start an INDI server with

`indiserver indi_asi_ccd`

and use KStars under Windows to remotely control the ASI camera

Planetary Imager (for focusing and imaging tests):
--------------------------------------------------------------

Planetary Imager needs OpenCV 3.0 (its not working with OpenCV 4.0) so we have to install it in parallel to v4.0 and tell cmake where to find it (***/usr/share/OpenCV***)

`cd ~/Documents/PlanetaryImager`
`git clone --recursive -b v0.7.0 https://github.com/GuLinux/PlanetaryImager.git `
`sudo apt-get install libboost-all-dev libccfits-dev qtdeclarative5-dev libusb-1.0-0-dev libopencv-dev cmake-curses-gui`
`mkdir build`
`cd build`
`cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DOpenCV_DIR=/usr/share/OpenCV`
`make all`
`sudo make install`

StarCharter:
----------------

Download clone of StarCharter from Github
`git clone https://github.com/dcf21/star-charter.git`

Install Gnu Scientific Library and imagemagick (needed for compilation of StarCharter).
`sudo apt-get install libgsl-dev imagemagick imagemagick-doc`

Before you start, StarCharter needs to download various data from the internet, including star catalogues, deep sky catalogues, and an image of the Milky Way to use to shade the background of star charts.

This can be done with the shell script setup.sh. The total download size will be around 500 MB.

`./setup.sh`

Since however the NanoPi is limited in memory the generation of star catalogues on this hardware is not working (aktually the NanoPi starts to swap on the SD and essentially stop, we have to do this installation on a more powerful desktop computer or server. When the script has been sucessfully run there, we just have to run the "setup.sh"  without the star catalogue generation by commenting the line:

    ./catalogue_merge.py

run "setup.sh"

`./setup.sh`

and then copy over the star catalogue from the desktop computer:

`cd data/stars/starCataloguesMerge`
`mkdir output`
`scp <user>@<server>:<star-charter-directory>/data/stars/starCataloguesMerge/output/* .`

then we can try the first example of a chart with e.g.

`../bin/starchart.bin demo_charts.sch`

To enable the plotting of ephemeris we need to install ephemeris-compute as well:

`git clone https://github.com/dcf21/ephemeris-compute.git`
`cd ephemeris-compute`
`./setup.sh`

To get the ephemeris demos of starcharters "jupiter_ephemeris.sch" and "venus_ephemeris.sch" running one needs to adjust the relative path of ephemeris_compute given by the parameter "ephemeris_compute_path"  to e.g. "../../ephemeris-compute/bin/ephem.bin" as well.

File repository on server:
-------------------------------

We first install smbclient to get access to the NAS file server

`sudo apt install smbclient`

we then can show the available shares with

`sudo smbclient -L //<nas file server>`

then generate an cifs credential file ***/root/.smbcredentials_\<nas file server>*** with the content

    username=allskycam
    password=\<unencrypted password>

where the username has to have rw rights on the AllSkyCam share on the file server. Then change the file permissions of this file to 600

`sudo chmod 600 /root/.smbcredentials_<server>`

and change the owner of the file to \<user>,  since the allskycam python script test for the mount point availability and tries to remount if the mount is broken. For this the mount shell command needs to be able to read the credentials file as user \<user> to prevent that the python script needs to run as root.

`sudo chown <user> /root/.smbcredentials_<server>`

We need also install the sh module which is used by the allskycam script to enable mount as a command in python

`pip3 install sh`

Finally we generate the mount directory and mount the share

`sudo mkdir /mnt/<servershare>`
`sudo mount -t cifs //<nas file server>/<share> /mnt/<servershare> -o credentials=/root/.smbcrede
ntials_<server>`

To make this mount permanent even during startup we add the following line to the mount table ***/etc/fstab***

    //<nas file server>/<share> /mnt/<servershare> cifs rw,user,credentials=/root/.smbcredentials_<server>,uid=<user>,gid=<user> 0 0

please note that we have enabled users to mount this point, so no sudo is necessary. By setting read permission only to \<user> mount is preventing the mounting of this mount point by any other user.

Optional Alternative: Enable SCP transfer of files without prompting for password:
-------------------------------------------------------------------------------------------------------
We copy the images with scp over the network using automatic ssh authentication:

We first generate a public/private key-pair on the source server
`ssh-keygen -t rsa`
which generates the files id_rsa (private key) and id_rsa.pub in the source server's .ssh directory of the user
then the file ***id_rsa.pub*** needs to be copied over to the destination server (into the .ssh directory) and appended there to the file authorized_keys.
Warning sshd is VERY picky about the permissions of the directory and does not accept automatic login if the following directories have wrong permissions:
***/home/\<new-user>*** needs to have only write permission for the user but not for the group or others
***/home/\<new-user>/.ssh*** needs to have 700 permissions
***/home/\<new-user>/.ssh/authorized_keys*** and ***/home/\<new-user>/.ssh/known_hosts*** need to have 600 permissions

Run allskycapture.py as service:
----------------------------------------

To run allskycapture.py as service (named allskycam) we define a new file ***allskycam.service*** under ***/lib/systemd/system/***
with the contents:

    [Unit]
    Description=AllSkyCamera service
    After=syslog.target
    
    [Service]
    Type=simple
    User=rainer
    Group=rainer
    WorkingDirectory=/home/rainer/Documents/AllSkyCam/AllSkyCapture
    ExecStart=/usr/bin/python3 -u /home/rainer/Documents/AllSkyCam/AllSkyCapture/allskycapture.py --time --details --autogain --maxgain 250 --gain 0 --debayer bl --maskaperture --analemma meanmidday
    StandardOutput=syslog
    StandardError=syslog
    SyslogIdentifier=allskycam
    
    [Install]
    WantedBy=multi-user.target

The important line for starting the AllSkyCapture script is the ***ExecStart=*** line. The command line parameter -u of python3 specifies that the python logs are not buffered, to enable realtime view of the allskycapture syslog. The other parameters after the AllSkyCapture script give the parameter settings when involved through the service start command.
To enable the syslog we have to generate a new rsyslog file ***/etc/rsyslog.d/allskycam.conf*** with the contents:

    if $programname == 'allskycam' then /var/log/allskycam.log
    & stop


then change the permissions of this file readable to rsyslogd

`sudo touch /var/log/allskycam.log`
`sudo chown syslog:adm /var/log/allskycam.log`

restart rsyslog

`sudo systemctl restart rsyslog`

then start the service

`sudo service allskycam start`

and check if it's running with

`sudo service allskycam status`

Enable Logrotation of allskycam.log log file:
-----------------------------------------------------

Just generate a file named /etc/logrotate.d/allskycam with the following content:

    /var/log/allskycam.log {
            weekly
            missingok
            compress
            copytruncate
            missingok
            dateext
            rotate 10
    }

Generate script to start DHT22 executable and make it sudoable:
---------------------------------------------------------------------------------

(see also tutorial in https://askubuntu.com/questions/155791/how-do-i-sudo-a-command-in-a-script-without-being-asked-for-a-password)

Create executable shell script for python execution of the DHT C++ code

`nano /home/rainer/Documents/AllSkyCam/AllSkyCapture/readdht22.sh`

insert the following lines into this file

    #!/bin/sh
    sudo /home/rainer/Documents/AllSkyCam/DHT/Release/DHT

and save the file and exit nano.
Then make the DHT executable sudoable without password entry:

Type 
`sudo visudo`
at the terminal to open the sudo permissions (sudoers) file

Around line 25, you'll see this line: 

    %sudo   ALL=(ALL:ALL) ALL

Below that line, insert the following line:

    username  ALL=(ALL) NOPASSWD: /home/rainer/Documents/AllSkyCam/DHT/Release/DHT

Exit the editor (Ctrl+X if nano)

