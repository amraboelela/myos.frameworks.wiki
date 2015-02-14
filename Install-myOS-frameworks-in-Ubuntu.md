Parent page: [[Install]]

* Install those packages:

        $ sudo aptitude install clang-3.7
        usr/bin$ sudo ln -s ../lib/llvm-3.7/bin/clang clang
        $ sudo aptitude install -y libz-dev libicu-dev
        $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev
        $ sudo aptitude install -y libtiff-dev libjpeg-dev
        $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
        $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev

* [[Install GNUstep Make package]]

* [[Install objc2 library in Ubuntu]]

* Install myos frameworks:
    
        myos/frameworks$ ./build.sh