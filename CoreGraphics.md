Parent page: [[Frameworks]]

<img src=http://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CoreAnimation_guide/Art/ca_architecture_2x.png>

* CoreGraphics is Cairo wrapper.
* GNUstep CoreGraphics uses [[Cairo]] graphics library. However, Apple calls its window system [[Quartz]] and graphics management libraries, Quartz 2D. [[Cairo]] is like Apple's Quartz 2D, and XWindow is like Apple's Quartz.
* UIView is CALayer wrapper, CALayer is CGLayer wrapper, CGLayer is CGContext wrapper, and CGContext comes from the  [[Window Context]].
* CoreGraphics framework in [[GNUstep]] is called [[Opal]].

##Classes
* [[CGContext]]
* [[CGLayer]]
* [[CGImage]]

##Depends on
* [[CoreFoundation]]
* [[Cairo]]
* [[IOKit]]

##See also
* [[Graphics Context]]
* [[Opal]]
* [[Quartz]]

##External links
* [Quartz 2D Programming Guide (Apple)](https://developer.apple.com/library/mac/#documentation/graphicsimaging/conceptual/drawingwithquartz2d/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007533-SW1)
* [CoreGraphics Framework (Apple)](http://developer.apple.com/library/ios/#documentation/CoreGraphics/Reference/CoreGraphics_Framework/_index.html)
* [Quartz (Wikipedia)](http://en.wikipedia.org/wiki/Quartz_%28graphics_layer%29)

