Parent page: [[Install]]

* The instructions in here are based on Linux Ubuntu, to install Ubuntu, go to: [www.ubuntu.com](http://www.ubuntu.com)
* To run Ubuntu as a virtual machine inside Mac OSX, check: [How to set up Ubuntu Linux on a Mac](http://www.tuaw.com/2009/09/07/how-to-set-up-ubuntu-linux-on-a-mac-its-easy-and-free/)
* Choose "Fixed size storage" and not "Dynamically expanding storage"
* You might want to put the size for the Hard disk to be 10 GB instead of the default 8 GB.
* In order to be able to ssh from mac to Ubunut virtual machine:
    * From menu, Click Virtual Machine > Preferences > Network > Host-only Networks, click on the add icon, then you should see vboxnet0
    * Click Settings > Network, click "Adapter 2" , click on "Enable Network Adapter", then choose Attached to: "Host-only Adapter", click OK.

##Install
* Install aptitude, which will be used in installing other packages later.

        $ sudo apt-get update
        $ sudo apt-get upgrade
        $ sudo apt-get install aptitude

* Install the following packages:

        $ sudo aptitude install openssh-server 

* Now from your Mac terminal, you can do ssh:

        ~$ ssh vuamr.local

    RSA key fingerprint is 1e:86:83:15:ed:52:19:9d:39:35:f3:17:af:90:77:58.
    Are you sure you want to continue connecting (yes/no)? yes
    Warning: Permanently added 'vuamr.local,192.168.56.102' (RSA) to the list of known hosts.
    amr@vuamr.local's password: 

* Then continue installing following packages:

        ~$ sudo aptitude -y install vim git-core git-doc git-gui git subversion lsb-core 

##Settings
**Set no need to put password when using sudo:**

* Run:

        $ sudo visudo

* Add:

        amr ALL=NOPASSWD: ALL

**Edit .bashrc file:**

* Run:

        ~$ sudo vim .bashrc

* Add:

        alias lh='ls -ltrh'
        export EDITOR="vim"
        export MYOS_PATH=~/myos

* Run:

        ~$ source .bashrc

**Generate config.sh file:**
* Copy config.sh.CopyMe file:

        ~/myos/sdk/scripts$ cp config.sh.CopyMe config.sh 

* Edit config.sh file and choose the write values for your environment by commenting and uncommenting lines, then save

         ~/myos/sdk/scripts$ vim config.sh

##GNUstep
* Create develop/resources directories:

        ~$ mkdir develop
        ~$ cd develop/
        develop$ mkdir resources
        develop$ cd resources/

* Get the source code of gnustep frameworks:

        resources$ svn co http://svn.gna.org/svn/gnustep/modules gnustep

* If resources/gnustep already exists then:

        gnustep/core$ svn up
        gnustep/dev-libs$ svn up

##Git
* To setup Git in Linux, check: [[Git]]

##Chameleon
* To get the latest Chameleon UIKit source code:

        resources$ git clone git@github.com:BigZaphod/Chameleon.git Chameleon

##Cocotron
* To get the latest Cocotron source code:

        $ sudo apt-get install mercurial
        resources$ hg clone https://code.google.com/p/cocotron/

##myOS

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

##Xcode
* Prepare your Xcode, check: [[Using Xcode]]