Parent page: [[CoreFoundation]]


##Array of NSObject's or id's
Since your array would be of NSObject type then, you would need to create custom retain / release callback functions to retain / release NSObject array objects, as following:

    const CFArrayCallBacks _kNSObjectArrayCallBacks =
    {
        0,
        NSObjectRetainCallBack,
        NSObjectReleaseCallBack,
        NULL,
        NULL
    };

    void * NSObjectRetainCallBack(CFAllocatorRef allocator, const void *value)
    {
        return [(NSObject *)value retain];
    }

    void NSObjectReleaseCallBack(CFAllocatorRef allocator, const void *value)
    {
        [(NSObject *)value release];
    }
    CFArrayRef sublayers = CFArrayCreate (NULL, {layer1, layer2, layer3, NULL}, 3, &kNSObjectArrayCallBacks);

* Since we will use Toll free bridging class CSArray, then the default CFArrayCallBacks will be kNSObjectArrayCallBacks, if the array was allocated using &#91;NSArray alloc&#93;. And will be _kCFNullArrayCallBacks if created using CFArrayCreate.
    const CFArrayCallBacks _kCFNullArrayCallBacks =
    {
      0,
      NULL,
      NULL,
      NULL,
      NULL
    };

