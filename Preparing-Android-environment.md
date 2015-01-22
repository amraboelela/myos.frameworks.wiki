Parent page: [[Install]]

* In .bash_profile add a line like this:

        export PATH=~/develop/adt/ndk:/Users/amr/develop/adt/sdk/tools:~/develop/adt/sdk/platform-tools:$PATH
        export STANDALONE_PATH=~/develop/adt/standalone
        export ANDROID_SOURCE_PATH=~/develop/adt/source
        export MYOS_PATH=~/myos

* Then:

        $ source .bash_profile

* Install ant:
    * Install brew package management from: http://brew.sh
    * Run the following:

        $ brew update
        $ brew install ant

##Create and run emulator
* Create emulator with name avd1:

        $ android create avd -n avd1 -t <targetID>

* Run the emulator named avd1:

        $ emulator -avd avd1 &
        $ disown

     disown is used so you can close the terminal without terminating the emulator

* For more details check: [How do I launch the Android emulator from the command line?](http://stackoverflow.com/questions/4974568/how-do-i-launch-the-android-emulator-from-the-command-line)

* You can also run the script:

        myos/android/frameworks/resources $ ./emulator.sh

##Standalone setup
* [[Standalone setup]]

##More details
* Follow the steps in "External links".

##Child pages
* [[Install Android Lunarlander example]]

##External links
* [Get the Android SDK](http://developer.android.com/sdk/index.html)
* [Android NDK](http://developer.android.com/tools/sdk/ndk/index.html)
* [Developing Objective-C apps for Android using Mac OS X](http://ivan.vucica.net/public/android-objc/Android%20Obj-C.pdf)
