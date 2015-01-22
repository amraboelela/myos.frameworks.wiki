Parent page: [[Install myOS frameworks]]

1. Install the following packages:

        $ sudo aptitude install -y libgl1-mesa-dev
        $ sudo aptitude install -y libegl1-mesa-dev

2. Then run:

        myos/frameworks/OpenGLES$ make clean
        myos/frameworks/OpenGLES$ make
        myos/frameworks/OpenGLES$ sudo make install
