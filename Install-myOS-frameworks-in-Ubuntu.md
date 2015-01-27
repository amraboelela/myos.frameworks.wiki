Parent page: [[Install]]

##Prerequisites (Ubuntu)

* Install those packages:

    $ sudo aptitude install -y clang
    $ sudo aptitude install -y libz-dev libicu-dev
    $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev clang
    $ sudo aptitude install -y libtiff-dev libjpeg-dev
    $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
    $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev

* Then install the following:
  * [[Install GNUstep Make package]]
  * [[Install objc2 library in Ubuntu]]

##Installing libraries and frameworks
    
        myos/frameworks$ ./build.sh

##Testing frameworks installation
* [[Check that frameworks are installed correctly]]