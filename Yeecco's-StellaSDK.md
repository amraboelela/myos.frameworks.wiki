It has a tool called Stella SDK. Stella SDK is an Objective-C based smartphone app development frameworks that allows existing skill sets to be reused for multiple smartphone platforms. It is comprised of the clang-based compiler tools and frameworks necessary for the app generation.

Frameworks that comes with Stella SDK include:
* Foundation: OpenStep compilant Foundation framework
* OpenGLES: OpenGLES framework
* StellaGraphics: Quartz2D/CoreGraphics compatible framework [Documentation] (http://46.137.248.168/docs/StellaGraphics/)
* StellaAnimation: QuartzCore/CoreAnimation compatible framework [Documentation] (http://46.137.248.168/docs/StellaAnimation/)
* StellaKit: UIKit compatible framework (without user interface elements) [Documentation](http://46.137.248.168/docs/StellaKit/)
* StellaStore: StoreKit compatible framework and commercialisation APIs (Amazon IAP, Tapjoy etc)
* StellaMedia: Stella frameworks for audio and video processing
* cocos2d-iphone 1.1 (a popular iOS game engine written in Objective-C) opensourced on [Github](https://github.com/stellasdk/cocos2d-iphone)

Stella SDK allows developers to use the same Xcode tool to develop for Android. Stella SDK comes with a tool called xcgen to generate Stella Xcode projects. Using xcgen, iOS Xcode projects can be automatically converted to ones that target either the Stella Android Simulator on Mac or real Android devices.

Built on top of Google Android's native development kit (NDK), Stella SDK is written in pure Objective-C language to bypass interim Java layer. No interpretation of byte codes are necessary at runtime, but machine codes are executed directly on CPU. With a multithreaded architecture, Stella SDK squeezes every bits of system resources to ensure best performance on Android devices. The NDK is a toolset that allows to implement parts of Android app using native-code languages such as C and C++.

Compared to Apportable, It seems more complex in usage, but still It is not clear if it convert Objective-C code to Java code or run the Objective-C code over Android. Apportable just convert the Objective-C code to Java code to run on Android.