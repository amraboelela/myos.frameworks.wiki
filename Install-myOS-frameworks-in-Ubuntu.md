Parent page: [[Install]]

##Prerequisites (Ubuntu)

    $ sudo aptitude -y install clang
    $ sudo aptitude -y install libz-dev libicu-dev
    $ sudo aptitude -y install libffcall1-dev libffcall1 libffi-dev libxml2-dev clang
    $ sudo aptitude -y install libtiff-dev libjpeg-dev
    $ sudo aptitude -y install libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
    $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev

* Then install the following:
  * [[Install GNUstep Make package]]
  * [[Install objc2 library in Ubuntu]]

##Installing libraries and frameworks
    
        myos/frameworks$ ./build.sh

##One by one frameworks install

* [[Install Foundation framework]]
* [[Install CoreFoundation framework]]
* [[Install CoreGraphics framework]]
* [[Install CoreText framework]]
* [[Install IOKit framework]]
* [[Install OpenGLES framework]]
* [[Install CoreAnimation framework]]
* [[Install CoreData framework]]
* [[Install UIKit framework]]

##Testing frameworks installation
* [[Check that frameworks are installed correctly]]