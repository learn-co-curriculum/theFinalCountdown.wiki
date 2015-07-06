##Lab Review


* First, connect the various view's to the viewcontroller.  
-Add property/action to the buttons.


(These FISTimer notes are not complete! 7/1/15, finish them)
### In creating the ``FISTimer`` object class (per the instructions, it states "Your timer should be its own class.")
* Create the ``FISTimerProtocol`` which must conform to the ``<NSObject>`` protocol.  It will have one ``@required`` method to be implemented.  It will look like this (this can be placed in the ``FISTimer.h`` file, above the ``@interface`` section for the ``FISTimer`` class.

```obj-c
@protocol FISTimerProtocol <NSObject>

@required

-(void)didUpdateWithTimeInterval:(NSTimeInterval)interval;

@end
```

* Create four properties in our ``FISTimer`` class as such.   
-One being of type ``NSTimeInterval`` called timeRemaining.  ``NSTimeInterval`` is used to specify a time interval, in seconds. 
-Another property will be of type id which conforms to the ``FISTimerProtocol`` protocol which will we refer to as the delegate.   
-Create another property of type ``NSTimer``.  You use the ``NSTimer`` class to create timer objects or, more simply, timers. A timer waits until a certain time interval has elapsed and then fires, sending a specified message to a target object. For example, you could create an ``NSTimer`` object that sends a message to a window, telling it to update itself after a certain time interval.   
-Lastly, there is a ``BOOL`` property.   
**THINGS TO NOTE:** The ``NSTimer`` & ``BOOL`` properties are readonly in the **.h** file and are set to readwrite in the **.m** file.

**.h file properties:**
```obj-c
@property (nonatomic) NSTimeInterval timeRemaining;
@property (nonatomic, weak) id<FISTimerProtocol> delegate;
@property (strong, nonatomic, readonly) NSTimer *timer;
@property (nonatomic, readonly) BOOL paused;
```   

**.m file properties:**
```obj-c
@property (strong, nonatomic, readwrite) NSTimer *timer;
@property (nonatomic, readwrite) BOOL paused;
```

* Create four methods in our ``FISTimer`` class as such:
```obj-c
-(instancetype)initWithTimeRemaining:(NSTimeInterval)interval;
-(void)startCountdown;
-(void)cancelCountdown;
-(NSTimeInterval)pauseCountdown;
```

* Implementation of the ``FISTimer`` class:
```obj-c
@implementation FISTimer

-(instancetype)initWithTimeRemaining:(NSTimeInterval)interval {
    
    self = [super init];
    
    if (self) {
        _timeRemaining = interval;
    }
    
    return self;
}

-(void) updateTime {
    
    self.timeRemaining -= 1;
    
    if (self.timeRemaining == 0) {
        [self stopCountdown];
    }
    
    [self.delegate didUpdateWithTimeInterval:self.timeRemaining];
}

-(void)startCountdown {
    SEL updateTimeSelector = @selector(updateTime);
    self.timer = [NSTimer scheduledTimerWithTimeInterval:(NSTimeInterval)1 target:self selector:updateTimeSelector userInfo:nil repeats:YES];
    self.paused = NO;
}


-(void)stopCountdown {
    [self.timer invalidate];
    self.timer = nil;
}

-(NSTimeInterval)pauseCountdown {
    [self stopCountdown];
    self.paused = YES;
    return self.timeRemaining;
}

-(void)cancelCountdown {
    [self stopCountdown];
    self.paused = NO;
}

@end
```