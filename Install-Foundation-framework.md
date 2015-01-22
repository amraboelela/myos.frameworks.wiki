Parent page: [[Install myOS frameworks]]

* Make

        myos/frameworks/Foundation$ CC=clang ./configure
        myos/frameworks/Foundation$ make clean
        myos/frameworks/Foundation$ make
        myos/frameworks/Foundation$ sudo make install

##Errors handling

* If you get:
    In file included from NSCFArray.m:29:
    ../Headers/Foundation/NSCFType.h:32:9: fatal error: 'CoreFoundation/CFBase.h' file not found
    #import <CoreFoundation/CFBase.h>

    * Try:
    myos/frameworks$ ./install-x11.sh clean
   

* If you get:

        NSException.m: In function ‘+[NSException initialize]’:
        NSException.m:813: error: ‘_objc_unexpected_exception’ undeclared (first use in this function)
        NSException.m:813: error: (Each undeclared identifier is reported only once

    * Then do this change in base/configure file:

        have_unexpected=no

        if test $have_unexpected = yes; then
