Parent page: [[Developing]]

* Should be according to the following:

    #pragma mark - Static C functions
    Here we put static c functions before the class implementation.

    @implementation <Class name>
    Then we start the class implementation.

    #pragma mark - Life cycle
    For methods that define the object life cycle, like init, dealloc should go here.

    #pragma mark - Accessors
    For methods that manipulate object properties, like, setWindow, setView, _setWindow, _setView, _getWindow, getView

    #pragma mark - Class methods
    For methods starts with +
    
    #pragma mark - Overridden methods
    For methods inherited and overridden, usually the method will contain [super ..];

    #pragma mark - Delegates
    For methods that responds to delegation calls like the methods implemented because of confirming to protocol.

    #pragma mark - Actions
    For methods that contains actions done by this object.

    #pragma mark - Notifications
    For methods that responds to notifications.

    #pragma mark - Helpers
    For methods used multiple times in code to prevent code repetition and help other methods to do their jobs.

    @end
    End of class implementation

    #pragma mark - Public C functions
    Here we put the public c functions which will be accessible by application developers.
    #pragma mark - Private C functions
    Here we put the private c functions which will be accessible only by framework developers (us).

