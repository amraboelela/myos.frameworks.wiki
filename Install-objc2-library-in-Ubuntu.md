Parent page: [[Install myOS frameworks in Ubuntu]]

* Make

        gnustep/dev-libs/libobjc2$ mkdir Build
        gnustep/dev-libs/libobjc2$ cd Build
        gnustep/dev-libs/libobjc2/Build$ sudo apt-get install cmake
        gnustep/dev-libs/libobjc2/Build$ cmake .. -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
        gnustep/dev-libs/libobjc2$ make && sudo -E make install