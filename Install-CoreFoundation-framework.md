Parent page: [[Install myOS frameworks]]

1. Install the following packages:

        $ sudo aptitude -y install libicu-dev libproc-dev

2. Then run:

        myos/frameworks/CoreFoundation$ make clean
        myos/frameworks/CoreFoundation$ make
        myos/frameworks/CoreFoundation$ sudo make install
