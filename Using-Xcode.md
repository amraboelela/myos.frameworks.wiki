Parent page: [[Developing]]

* Xcode make things much easier and faster. However, You will still need the virtual machine to compile the frameworks and run your testing applications. If you like to view / edit any file using Xcode when you are using MacBook machine, then you can do:
    amrpro:develop amr$ git clone git@github.com:amraboelela/myuikit kit

* You need to git clone the myuikit wiki also to see it in the project, and then you can also edit it from Xcode:
    amrpro:develop amr$ git clone git@github.com:amraboelela/myuikit.wiki wiki-kit

* Using kit.xcodeproj, from finder, go to develop/myos/ubuntu/frameworks then:
    open the project file: frameworks.xcodeproj

* After you are done editing, you can copy the edited file(s) to your virtual machine, like:
    amrpro:UIKit amr$ scp UIApplication.m vmamr.local:develop/myos/ubuntu/frameworks/UIKit

** Or do git commit and push from xcode, then in the virtual machine do git pull:
    myos/ubuntu/frameworks$ git pull

** Or you can run install.sh which now has "git pull" included:
    myos/ubuntu/frameworks$ ./install.sh

* '''Note''': for fixing simple compilation errors, it is easier and faster to do that from the virtual machine.