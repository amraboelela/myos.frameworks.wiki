Parent page: [[Developing]]

* Xcode make things much easier and faster. However, You will still need the virtual machine to compile the frameworks and run your testing applications. If you like to view / edit any file using Xcode when you are using MacBook machine, then you can do:

         myos$ git clone git@github.com:amraboelela/myos.frameworks frameworks

* You need to git clone the myuikit wiki also to see it in the project, and then you can also edit it from Xcode:

        myos$ git clone git@github.com:amraboelela/myos.frameworks.wiki wiki-frameworks

* Using kit.xcodeproj, from finder, go to myos/frameworks then:

         open the project file: frameworks.xcodeproj

* After you are done editing, you can copy the edited file(s) to your virtual machine, like:

         UIKit$ scp UIApplication.m vmamr.local:myos/frameworks/UIKit

* Or do git commit and push from xcode, then in the virtual machine do git pull:

         myos/frameworks$ git pull

* Or you can run install.sh which now has "git pull" included:

         myos/frameworks$ ./install.sh

* **Note**: for fixing simple compilation errors, it is easier and faster to do that from the virtual machine.