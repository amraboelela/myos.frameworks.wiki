Parent page: [[Install myOS frameworks]]

1. Compile and Run BigApple example:

        myos/examples/UIKit/BigApple$ make clean
        myos/examples/UIKit/BigApple$ make
        myos/examples/UIKit/BigApple$ openapp ./BigApple.app
        myos/examples/UIKit/BigApple$ openapp --debug ./BigApple.app

##Handling Errors

- If you get:

In file included from /usr/include/sys/param.h:28:
/usr/include/linux/param.h:4:10: fatal error: 'asm/param.h' file not found #include &lt;asm/param.h&gt;

* Then run:

        $ locate param.h | grep asm

/usr/include/i386-linux-gnu/asm/bootparam.h
/usr/include/i386-linux-gnu/asm/param.h

        $ cd /usr/local/include/
        $ sudo ln -s /usr/include/i386-linux-gnu/asm/ asm

- If it gives you:

        error while loading shared libraries: libgnustep-base.so.1.23: cannot open shared object file: No such file or directory

* Then run:

        $ sudo ldconfig