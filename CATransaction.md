Parent page: [[CoreAnimation]]

* Each transaction has a set of CABasicAnimation objects.
* The CATransaction class will create, maintain the [[Render Tree]].
* At commit, the render tree gets constructed, or updated
* There will be a repeated timer every 0.05 seconds, which handle transactions, maintain the Render Tree, and run the [[CACompositor]].
* The [[CACompositor]] functionality will be inside the CATransaction class.

##Methods

##Class methods

* activate, currentState, synchronize, beginWithoutBlocking, animationTimingFunction, disableActions, animationDuration, setAnimationTimingFunction:, setAnimationDuration:, setCompletionBlock:, completionBlock, valueForKey:, lock, unlock, begin, setValue:forKey:, commit, flush, setDisableActions

##Instance methods

* _addTimer:

##See also
* [[Presentation Tree]]
* [[CACompositor]]
* [[CAAction]]

##External links
* [CATransaction Class Reference (Apple)](https://developer.apple.com/library/mac/#documentation/GraphicsImaging/Reference/CATransaction_class/Introduction/Introduction.html#//apple_ref/occ/cl/CATransaction)

