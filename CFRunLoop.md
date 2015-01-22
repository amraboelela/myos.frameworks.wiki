Parent page: [[CoreFoundation]]

* Our CFRunLoop will wrap the NSRunLoop structure.
* CFRunLoop has c functions which is same like [[NSRunloop]] methods, but instead of using Objective-C, it uses global c-functions. The reason it is c functions and not Objective-c methods, is to be as fast as possible, as those methods will get called frequently inside the application run loop.

##See also
* [[NSRunLoop]]

##External links
* [CFRunLoop Reference](http://developer.apple.com/library/ios/#DOCUMENTATION/CoreFoundation/Reference/CFRunLoopRef/Reference/reference.html)
* [Threading Programming Guide](http://developer.apple.com/library/ios/#DOCUMENTATION/Cocoa/Conceptual/Multithreading/Introduction/Introduction.html)
* [Concurrency Programming Guide](http://developer.apple.com/library/ios/#DOCUMENTATION/General/Conceptual/ConcurrencyProgrammingGuide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40008091)

