Parent page: [[Install]]

##Prerequisites

    $ sudo aptitude -y install libffcall1-dev libffcall1 libffi-dev libxml2-dev clang
    $ sudo aptitude -y install libtiff-dev libjpeg-dev
    $ sudo aptitude -y install libicu-dev
    $ sudo aptitude -y install libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev

* Then install the following:
    * [[Install objc2 library]]

##Installing frameworks

##Using install script

* Usage:
    
        frameworks/resources$ ./install.sh {scheme} {target}

* **scheme:** Can be full, clean, if left empty it will be simple install
    * **full:** To run first time configurations, install prerequisite packages, install Foundation framework, and use make clean
    * **clean:** To run "make clean" before installing every framework (except Foundation)
* **target:** Is either x11 or android, by default it is x11. If target parameter exist then scheme is required. 

* Examples:
    
        frameworks$ ./install.sh full
        frameworks$ ./install.sh clean
        frameworks$ ./install.sh

        frameworks/resources$ ./install.sh full android
<font color="red"><b>Invalid example:</b></font>
        
        frameworks/resources$ ./install.sh android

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

