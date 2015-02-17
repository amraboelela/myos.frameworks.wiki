Parent page: [[Install]]

* Install clang: http://llvm.org/apt

        $ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise main'
        $ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.4 main'
        $ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.5 main'
        $ sudo add-apt-repository 'deb http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu precise main'
        $ wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|sudo apt-key add -
        $ sudo apt-get update
        $ sudo aptitude install clang-3.7
        $ cd /usr/bin
        usr/bin$ sudo ln -s clang-3.7 clang
        usr/bin$ sudo ln -s clang++-3.7 clang++

* Install those packages:

        $ sudo aptitude install -y libz-dev libicu-dev
        $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev
        $ sudo aptitude install -y libtiff-dev libjpeg-dev
        $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
        $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev mesa-utils

* [[Install GNUstep Make package]]

* [[Install objc2 library in Ubuntu]]

* [Screen Resolution Problem with Ubuntu and VirtualBox](http://askubuntu.com/questions/451805/screen-resolution-problem-with-ubuntu-14-04-and-virtualbox)

        ~$ sudo apt-get install virtualbox-guest-dkms virtualbox-guest-utils virtualbox-guest-x11

* Restart Ubuntu virtual machine.
* To fix [GLX visual issue in Ubuntu 12.04](http://askubuntu.com/questions/475972/error-couldnt-find-rgb-glx-visual-or-fbconfig-ubuntu-12-04)

        ~$ sudo apt-get remove --purge xserver-xorg
        ~$ sudo apt-get install xserver-xorg
        ~$ sudo dpkg-reconfigure xserver-xorg
        ~$ sudo reboot

* Install myos frameworks:
    
        myos/frameworks$ ./build.sh