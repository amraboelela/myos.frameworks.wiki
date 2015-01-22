Parent page: [[Install myOS frameworks]]

* Install required packages, including cairo:

    $ sudo aptitude -y install libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev

* Install IOKit framework, by running:

        myos/frameworks/IOKit/X11$ sudo cp *.h /usr/local/include/IOKit
        myos/frameworks/IOKit/X11$ make clean
        myos/frameworks/IOKit/X11$ make
        myos/frameworks/IOKit/X11$ sudo make install

* For Android environment use myos/frameworks/IOKit/Android instead.
