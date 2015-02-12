Parent page: [[Install]]

* Install clang: http://llvm.org/apt

        $ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise main'
        $ sudo add-apt-repository 'deb http://llvm.org/apt/precise/ llvm-toolchain-precise-3.4 main'
        $ sudo add-apt-repository 'deb http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu precise main'
        $ wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|sudo apt-key add -
        $ sudo aptitude install clang-3.4 clang-3.4-doc libclang-common-3.4-dev libclang-3.4-dev libclang1-3.4 libclang1-3.4-dbg libllvm-3.4-ocaml-dev libllvm3.4 libllvm3.4-dbg lldb-3.4 llvm-3.4 llvm-3.4-dev llvm-3.4-doc llvm-3.4-examples llvm-3.4-runtime clang-modernize-3.4 clang-format-3.4 python-clang-3.4 lldb-3.4-dev

* Install those packages:

        $ sudo aptitude install -y libz-dev libicu-dev
        $ sudo aptitude install -y libffcall1-dev libffcall1 libffi-dev libxml2-dev
        $ sudo aptitude install -y libtiff-dev libjpeg-dev
        $ sudo aptitude install -y libx11-dev libxt-dev libxtst-dev libcairo2-dev liblcms1-dev
        $ sudo aptitude install -y libgl1-mesa-dev libegl1-mesa-dev

* [[Install GNUstep Make package]]

* [[Install objc2 library in Ubuntu]]

* Install myos frameworks:
    
        myos/frameworks$ ./build.sh