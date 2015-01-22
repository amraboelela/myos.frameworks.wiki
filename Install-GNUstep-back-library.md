Parent page: [[Install myOS frameworks]]

1. First install the following packages

        $ sudo aptitude -y install libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev

2. Install the library

        gnustep/core/back$ make clean
        gnustep/core/back$ make
        gnustep/core/back$ sudo make install