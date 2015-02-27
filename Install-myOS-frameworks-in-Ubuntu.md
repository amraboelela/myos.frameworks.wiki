Parent page: [[Install]]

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

* Install those packages:

        $ sudo aptitude install clang-3.4
        $ sudo aptitude install -y libz-dev libicu-dev
        $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev
        $ sudo aptitude install -y libtiff-dev libjpeg-dev
        $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
        $ sudo aptitude install -y libgl1-mesa-dev mesa-common-dev libegl1-mesa-dev mesa-utils libgles2-mesa-dev

* [[Install GNUstep Make package]]

* [[Install objc2 library in Ubuntu]]

* Install myos frameworks:
    
        myos/frameworks$ ./build.sh