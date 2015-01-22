Parent page: [[Android]]

We need to build it from the source then we can slowly change the source to what we need. Also the source will give us an insight of how things work and what libs they use internally. It is also amazing that they also use Ubuntu and lots of the packages they install, we also install, like mesa and x11 packages.  

Building up the environment for Android Source Code:

1. Creating VBox Machine:
    * Create new VBox machine:
        * Name: <Android Dev>
        * System: Linux
        * Type: Ubuntu (64bit)
        * RAM: 2048 GB (assign more if possible)
        * HDD: 10GB (dynamic) - used for Ubuntu installation.
    * Select the created machine, go to settings
        * Add another network interface attached to Host-only adapter for ssh.
        * Add another HDD 45GB (dynamic) - used as workspace.
        * Add another processer under System > Processor to speed up the machine (in case of multi-core host machine).

2. Ubuntu installation:
    * Download Ubuntu Desktop 12.04. [http://www.ubuntu.com/download]
    * Start the VBox machine and mount the downloaded Ubuntu iso.
    * Proceed with the installation process, make sure of using the 10GB HDD for installation.
3. Android Source Environment:
    * JDK installation:
        1. Download "jdk-6u45-linux-x64.bin":http://www.oracle.com/technetwork/java/javase/downloads/jdk6downloads-1902814.html
        2. Open the download location and run the following in the terminal.
<pre><code>$ chmod +x jdk-6u45-linux-x64.bin
$ sudo ./jdk-6u45-linux-x64.bin
$ sudo mv jdk1.6.0_45 /usr/lib/jvm/
$ sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.6.0_45/bin/java 1
$ sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.6.0_45/bin/javac 1
$ sudo update-alternatives --install /usr/bin/javaws javaws /usr/lib/jvm/jdk1.6.0_45/bin/javaws 1
$ sudo update-alternatives --config java
$ sudo update-alternatives --config javac
$ sudo update-alternatives --config javaws</code></pre>
    * Installing required packages (Ubuntu 12.04) in this "link":http://source.android.com/source/initializing.html
4. Download source code in this "link": [http://source.android.com/source/downloading.html]
    Note: init for master branch.
5. Building source code:
    * Under the source directory run the following in terminal
<pre><code>$ source build/envsetup.sh
$ lunch full-eng</code></pre>
    * Error Mitigation:
<pre><code>ERROR: “_FORTIFY_SOURCE” redefined [-Werror]
FIX:
The error can be fixed by changing the HOST_GLOBAL_CFLAGS on line 56 in build/core/combo/HOST_linux-x86.mk from
HOST_GLOBAL_CFLAGS += -D_FORTIFY_SOURCE=0 
to
HOST_GLOBAL_CFLAGS += -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0</code></pre>
<pre><code>ERROR:  external/oprofile/libpp/format_output.h:94:22: error: reference ‘counts’ cannot be declared ‘mutable’ [-fpermissive] 
FIX: 
in external/libpp/format_output.h b/libpp/format_output.h 
 -               mutable counts_t & counts; 
 +               counts_t & counts; </code></pre>
<pre><code>ERROR:  frameworks/compile/slang/slang_rs_export_foreach.cpp:247:23: error: variable ‘ParamName’ set but not used [-Werror=unused-but-set-variable] 
FIX: 
in android/ics/frameworks/compile/slang/Android.mk 
-local_cflags_for_slang := -Wno-sign-promo -Wall -Wno-unused-parameter -Werror 
+local_cflags_for_slang := -Wno-sign-promo -Wall -Wno-unused-paramete</code></pre>
<pre><code>ERROR:  external/gtest/src/../include/gtest/internal/gtest-param-util.h:122:11: error: ‘ptrdiff_t’ does not name a type
FIX: 
in external/gtest/internal/gtest-param-util.h 
 #include <vector> 
+#include <cstddef> 
 #include <gtest/internal/gtest-port.h></code></pre>
<pre><code>ERROR: undefined reference to `pthread_....
FIX:
add "LOCAL_LDLIBS := -lpthread -ldl" in external/llvm/llvm-host-build.mk</code></pre>
    * Run make command
<pre><code>$ make -j4</code></pre>

##Child page

* [[Setup Android Virtual Machine]]

##External links
* [source.android.com](http://source.android.com)

####Fixing common error links
* [blog.markloiseau.com](http://blog.markloiseau.com/2012/07/how-to-compile-android-on-ubuntu-12-04/)
* [groups.google.com](https://groups.google.com/forum/?fromgroups#!topic/android-building/AgeruY7XIwQ)

