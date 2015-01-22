Parent page: [[OpenGL]]

* Synchronizing drawing to the refresh rate of the screen, allows a smooth update to the screen contents, without tearing.
* I found that VSync (which fixes tearing) doesn't work in the virtual box but it work when you boot as Ubuntu. However it causes the rate to drop to 40 fps. Also it causes stuttering when you move the mouse around  quickly (in UIImage example). To fix the stuttering problem, I'll start working on making animation work on a separate thread. Triple buffering can also help remove stuttering in VSync as the rate can go back close to 60 fps while taking extra memory, however when I tried it in X11, using a xorg.conf.d config file, I got a blank screen when restarting Ubuntu.

##Child pages
* [[Triple buffering]]

##See also
* [[CADisplayLink]]

##External links
* [Drawing With OpenGL ES](http://developer.apple.com/library/ios/#documentation/3DDrawing/Conceptual/OpenGLES_ProgrammingGuide/WorkingwithEAGLContexts/WorkingwithEAGLContexts.html)
* [OpenGL Tearing Problem](http://stackoverflow.com/questions/2656531/opengl-tearing-problem)
* [glxext.h](http://www.opengl.org/registry/api/glxext.h)
* [SGI_video_sync—The Video Synchronization Extension](http://www-f9.ijs.si/~matevz/docs/007-2392-003/sgi_html/ch11.html#LE37188-PARENT)
* [Alternative to glXWaitVideoSyncSGI](http://www.opengl.org/discussion_boards/showthread.php/176561-Alternative-to-glXWaitVideoSyncSGI)
* [OpenGL window systems screen tearing prevention](http://stackoverflow.com/questions/14291083/opengl-window-systems-screen-tearing-prevention)
* [How to enable VSYNC in OpenGL](http://stackoverflow.com/questions/2083912/how-to-enable-vsync-in-opengl)
* [OpenGL vsync Notes](http://www.bitsphere.co.za/gameDev/openGL/vsync.php)
* [MESA_swap_control.spec](http://www.opensource.apple.com/source/X11server/X11server-85/mesa/Mesa-7.2/docs/MESA_swap_control.spec)
* [VSYNC and Triple buffering](http://us.battle.net/d3/en/forum/topic/6368648176)
* [Remove XInitThreads() (and hence XLockDisplay/XUnlockDisplay) - Make X11 Display usage lock free](https://jogamp.org/bugzilla/show_bug.cgi?id=616)

