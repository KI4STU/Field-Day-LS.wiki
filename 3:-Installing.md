# Installing
Installation takes a while. The installation of the actual FDLS server doesn't take long, but the overall process does as a result of the number of supporting packages (sql server, web server, etc.) that get installed. Most of the installation can be left unattended, but a few questions will need to be answered along the way. Here is a rough timescale:

* install git: 90 seconds
* from running 'install.sh' until "apache" question: 2 minutes
* from "apache" question until "dbconfig" question: 30 minutes
* from "dbconfig" question until "power savings" question: 5 minutes
* from "power savings" question until reboot: 2 minutes

This works out to about 40 minutes total from when you first start the install script until the pi reboots. It doesn't account for how long it'll take for you to copy the initial raspbian image to an sdcard, get internet access configured, run through 'raspi-config', and update/patch the system.

## The Pi
The server should run on any model Pi, but was built with the expectation that it would be run on a Pi ZeroW. It should do equally well on another Pi model with a wireless adapter that supports AP mode (not all adapters do). It needs a minimum of resources, so the _lite_ version of Raspbian and a 4G SD card will suffice. It should also run on other linux-based systems, but none have been tested. The system is designed and expected to run headless (without keyboard/monitor), but keyboard and monitor (or VNC if you did a full Raspbian install) can be used if you so desire.
### Fresh Install
Install Raspbian on an SD card. Upon first boot, log in (via ssh or keyboard/monitor) and perform some basic initial setup, like you would do on any fresh Pi install:
* Change the default password 
* Run `sudo raspi-config`
* Run `sudo apt-get update` and `sudo apt-get dist-upgrade` to patch the system (this takes about 30 minutes on a Pi ZeroW with cable internet)

You'll probably have a reboot after running raspi-config, and another after the system updates. When all that is done, you can pull down FDLS. This can be done via ssh, or within a terminal window if you're running a GUI:
* Run `sudo apt-get install git`
* Clone the FDLS server software onto the Pi: `git clone https://github.com/KI4STU/Field-Day-LS.git`
* Change into the FDLS directory: `cd Field-Day-LS`
* Run the installer: `./install.sh`

The installer script should step through the rest of the installation process. It takes quite a while to complete. Most of the time is spent downloading and installing packages to support the server.

During the installation process, you'll eventually be asked which webserver to reconfigure. Select _apache2_.

[[images/httpd.png|alt="webserver question"]]

Later, you'll be asked a couple of questions about the _phpmyadmin_ installation. First, it'll ask you if you want to use dbconfig, answer _YES_:

[[images/dbconfig.png|alt="dbconfig question"]]

Then, it'll ask for a password that _phpmyadmin_ should use for its account. For ease, it's recommended to set this to _fieldday_. If you set it to something else, the perl and several php scripts will need to be reconfigured to use the new password. Here's what the prompts look like:

[[images/phpmyadmin.png|alt="phpmyadmin config screenshot"]]

When the installation has completed, the Pi will reboot. When it comes back up, it should be acting like an access point, and you should be able to connect to a new WiFi network named _fieldday_. Note: if you connect to this network, you will not have internet access!
