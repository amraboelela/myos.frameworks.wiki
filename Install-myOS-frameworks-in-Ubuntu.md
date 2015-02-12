Parent page: [[Install]]

* Install clang: http://llvm.org/apt

  * main

    `$ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise main'`

    `$ sudo add-apt-repository 'deb-src http://llvm.org/apt/precise/ llvm-toolchain-precise main'`

  * 3.4

    `$ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.4 main'`

    `$ sudo add-apt-repository 'deb-src http://llvm.org/apt/precise/ llvm-toolchain-precise-3.4 main'`

  * 3.5

    `$ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.5 main'`

    `$ sudo add-apt-repository 'deb-src http://llvm.org/apt/precise/ llvm-toolchain-precise-3.5 main'`

  * Common

    `$ sudo add-apt-repository 'deb http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu precise main'`

* Install those packages:

        $ sudo aptitude install -y libz-dev libicu-dev
        $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev
        $ sudo aptitude install -y libtiff-dev libjpeg-dev
        $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
        $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev

* [[Install GNUstep Make package]]

* [[Install objc2 library in Ubuntu]]

* Install myos frameworks:
    
        myos/frameworks$ ./build.sh