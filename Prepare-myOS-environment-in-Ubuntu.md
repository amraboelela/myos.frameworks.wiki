Parent page: [[Install]]

* Install Ubuntu 12.04.5 Desktop (64-bit) from: [Ubuntu Alternative downloads](http://www.ubuntu.com/download/alternative-downloads)
* To run Ubuntu as a virtual machine inside Mac OSX, check: [How to set up Ubuntu Linux on a Mac](http://www.tuaw.com/2009/09/07/how-to-set-up-ubuntu-linux-on-a-mac-its-easy-and-free/)
* Choose "Fixed size storage" and not "Dynamically expanding storage"
* You might want to put the size for the Hard disk to be 10 GB instead of the default 8 GB.
* In VirtualBox, Settings > System > Processors > Execution Cap: set it to 100%
* In VirtualBox, Settings > Display > Video Memory: set it to 64MB
* In VirtualBox, Settings > Display: Choose Enable 3D Acceleration
* In VirtualBox, Settings > Network > Adapter 1 > Attached to: set it to NAT
* In order to be able to ssh from mac to Ubunut virtual machine:
    * Turn off Ubuntu virtual machine
    * From menu, Click VirtualBox > Preferences > Network > Host-only Networks, click on the add icon, then you should see vboxnet0
    * Click Settings > Network, click "Adapter 2" , click on "Enable Network Adapter", then choose Attached to: "Host-only Adapter", then click Advanced, and check "Cable Connected" checkbox, then click OK.
    * Click Start to restark your Ubuntu virtual machine

##Install required packages
* WARNING: DO NOT do `sudo apt-get update` as X11 packages version 10.1.3 have lots of issues
* Install aptitude, which will be used in installing other packages later.

        $ sudo apt-get install aptitude

* Install the following packages:

        $ sudo aptitude install openssh-server 

* Turn off Ubuntu virtual machine, then start it again.
* Now from your Mac terminal, you can do ssh:

        ~$ ssh <username>@<machine name>.local 

* [Screen Resolution Problem with Ubuntu and VirtualBox](http://askubuntu.com/questions/451805/screen-resolution-problem-with-ubuntu-14-04-and-virtualbox)

        ~$ sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11

* To fix [GLX visual issue in Ubuntu 12.04](http://askubuntu.com/questions/475972/error-couldnt-find-rgb-glx-visual-or-fbconfig-ubuntu-12-04)

        ~$ sudo apt-get remove --purge xserver-xorg
        ~$ sudo apt-get install xserver-xorg
        ~$ sudo dpkg-reconfigure xserver-xorg
        ~$ sudo reboot

* Then continue installing following packages:

        ~$ sudo aptitude -y install vim git-core git-doc git-gui git subversion lsb-core 

##Settings
* Setup Git in Linux, check [[Git]]

* Set no need to put password when using sudo:

  * Run:

        `$ sudo visudo`

  * Add:

        `amr ALL=NOPASSWD: ALL`

* Edit .bashrc file:

  * Run:

        `~$ sudo vim .bashrc`

  * Add:

        `alias lh='ls -ltrh'`

        `export EDITOR="vim"`

        `export MYOS_PATH=~/myos`

        `export LD_LIBRARY_PATH=/usr/local/lib`

        `export DISPLAY=:0`

  * Run:

        `~$ source .bashrc`

##GNUstep
* Create develop/resources directories:

        ~$ mkdir resources
        ~$ cd resources/

* Get the source code of gnustep frameworks:

        resources$ svn co http://svn.gna.org/svn/gnustep/modules gnustep

##myOS

* Create myos directory:

        ~$ mkdir myos
        ~$ cd myos
        ~/myos$

* Clone myOS repositories:

        ~/myos$ git clone git@github.com:amraboelela/myos.frameworks frameworks
        ~/myos$ git clone git@github.com:amraboelela/myos.applications applications
        ~/myos$ git clone git@github.com:amraboelela/myos.sdk sdk
        ~/myos$ git clone git@github.com:amraboelela/myos.examples examples
        ~/myos$ git clone git@github.com:amraboelela/myos.myapps myapps
        ~/myos$ git clone git@github.com:amraboelela/myos.libraries libraries
        ~/myos$ git clone git@github.com:amraboelela/myos.frameworks.wiki wiki-frameworks

* Generate config.sh file:
  * Copy config.sh.CopyMe file:

        `~/myos/sdk$ cp config.sh.CopyMe config.sh`

  * Edit config.sh file and choose the right values for your environment by commenting and uncommenting lines, then save

         `~/myos/sdk$ vim config.sh`

##Xcode
* Prepare your Xcode, check: [[Using Xcode]]