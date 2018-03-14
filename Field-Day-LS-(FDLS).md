# Introduction
## What it is
Field Day Log Server (aka Field Day LS, FDLS) is a perl-based server application intended to receive Field Day log entries from HamLog clients and store them in a mysql database. A small php-based web application is included which can display various statistics and data from the contact log.
## How it came about
A fledgling club, the Barred Owl Radio Club, used paper logs during their first Field Day operation. A couple hundred contacts were made, and paper worked okay, but a more efficient logging method was desired. Some sort of electronic logging system seemed like a good next step. Various options were considered: custom built arduino-based hardware loggers, N1MM+, hacked QuickPad Pro devices running custom code, FDLog, and of course resignation to just use paper again. HamLog on android was initially discounted; the client software seemed like it might fit the bill, but the server only ran on OSX, and the power drain to run a laptop for 24 hours was too much. Since the club operates in the battery class, a very low power logging solution was desired.
Detrick, K4IZ (then KI4STU), decided one day to capture network traffic between the HamLog android clients and the OSX server. It turned out that the communication protocol between client and server was very simple. And thus the effort to develop a compatible open source server began.
### In the interest of openness
Early this year I learned of a similar open-source server application written by the original author of HamLog. While very similar on the surface, there are some differences under the hood. The author also wrote a [blog entry](http://blog.pignology.net/2017/04/hamlog-field-day-server-with-twist.html) about it, which includes a link to the other server software. Some ideas (install script, web interface) from that server package have been adopted by FDLS.
## What it isn't
It isn't capable of rig control (neither the original Pignology application or the open source server).
# Prerequisites
A Linux machine with perl and mysql at the minimum. Optionally php (for the simple Web interface), phpmyadmin (to ease mysql administration), and a Web server (apache has been tested, but as simple as it all is another should work). HamLog client software running on android, iOS, or OSX. It should be noted that these applications are not free or open source. It should also be noted that it has only been tested with android clients and it is expected that additional development, however minor, will be needed to suport the apple clients.  
Development was done on a Raspberry Pi model B, and the inaugural Field Day run was on a Raspberry Pi Zero W. It should likely work on similar Linux systems.
# Installing
## The Pi
The server should run on any model Pi, but was built with the expectation that it would be run on a Pi ZeroW. It should do equally well on another Pi model with a wireless adapter that supports AP mode (not all adapters do). It needs a minimum of resources, so the _lite_ version of Raspbian and a 4G SD card will suffice.
### Fresh Install
Install Raspbian on an SD card. Upon first boot, log in (via ssh or keyboard/monitor) and perform some basic initial setup:
* Change the default password
* Run _sudo raspi-config_
* Run _sudo apt-get update_ and _sudo apt-get dist-upgrade_ to patch the system (this takes about 30 minutes on a Pi ZeroW with cable internet)

You'll probably have a reboot after running raspi-config, and another after the system updates. When all that is done, you can pull down FDLS:
* Run _sudo apt-get install git_
* Clone the FDLS server software onto the Pi: _git clone https://github.com/KI4STU/Field-Day-LS_
* Change into the FDLS directory: _cd Field-Day-LS_
* Run the installer: _./install.sh_

The installer script should step through the rest of the installation process.

# Configuration
# Testing
# Field Day
# After Actions
## In The Field
## Log Submission
## Data Export
## Data Purge
# Support