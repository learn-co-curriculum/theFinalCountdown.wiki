##Lab Review

### Creating constraints using ``Autolayout/size classes`` in Interface Builder.  

[[-- 7/10/15 Follow up notes to review for iOS-0615 class.  SLOW DOWN!  Be more methodical with what you're reviewing.  Ask WHY?.  Let them try to answer the why relating to auto layout.  Also, set the timer label to be centered to the UIDatePicker (did not do that in the review).  Don't be afraid of a long review, if it's > an hour - have them take a break and then carry on.  In coming to the part regarding the SELECTOR, either go hard at it and go into detail what is going on there or don't (don't half-ass it). --]]

* Go to storyboard, turn on size classes, fix the inferred size of the phone so we get somewhat of a feel of what we’re working with  
* Move stuff around to make it look somewhat of where it should end up (starting with just ``UIDatePicker`` (constrain that) then add in Time ``Label``, then lower ``View`` which serves as the grey lower half, start ``button``, and lastly the pause ``button``. 
* Show various ways of setting constraints, show them my favorite in the “Documents Outline”, where you can click and drag to the various views in that listing, setting up multiple ones at the same time    
* Date Picker has intrinsic size, height being 162 (we will NOT attempt to make constraints to conflict with that, we will pin the top, leading and trailing of view it’s in and work from that). See this [LINK](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/UIKitUICatalog/UIDatePicker.html#//apple_ref/doc/uid/TP40012857-UIDatePicker) for working with Autolayout and ``UIDatePicker``'s    * Using the TAI FIGHTER HERE WORKS!  Uncheck constrain to Margins.  Run it, constantly be running. Show them how this works.. Show another way they could to this using the Document Outline.  
* Drag a new label onto the view, Center the X and Center the Y to the superview - see below.  
* Constantly be running!  
* Setup the lower ``view`` to be gray and cover half the superview screen (see below for constraints)  
* Regarding the start ``button`` and pause ``button``, set their constraints using Center X and Center Y to the grey view.  
* SIZE to fit content is Command + “=“ Good at fixing label size/button size  
* Setup label to be hidden in IB  
* Drag over the properties of EVERYTHING in the view, as well as two IBActions for the Start and Pause button.  
* Run and run often.  Run after NSLogging within the buttons to make sure everything is hooked up and working!  
* do a quick review of the UIView animationwithduration they just learned in animation the alpha down to 0 of the date picker when they hit start, and bring the alpha back to 1.0 when they hit pause.

##Size Class for Horizontal
* Practice this using the size class, but these are the only options in changing the position: https://developer.apple.com/library/ios/recipes/xcode_help-IB_adaptive_sizes/chapters/ChangeViewPosition.html#//apple_ref/doc/uid/TP40014436-CH9-SW1  
* COMMAND + DELETE in highglintg certain views in the summary tab - A runtime object for an uninstalled constraint is still created. However, it is not included in the view hierarchy.  <— per apple docs, by doing this on all our views then we only want the label to appear in the center of the screen.  Also - if we want a new center x and Y, DISABLE just the x and y constrains that came over from the label before and ADD two new constrains for x and y in this particular view

##CONSTRAINTS TO USE

``DATE PICKER``  
Trailing —> Superview.trailing [0 const, 1 multiplier]  
Leading —> Superview.leading [0 const, 1 multiplier]  
Top —> Top LayoutGuid.Bottom [0 const, 1 multiplier]

``TIME LABEL``  
Center Y —> Superview.Center Y [0 const, 0.6 multiplier]  
FOR LANDSAPE: Center Y —> Superview.Centre Y [0 const, 1.0 multiplier]  
  
Center X —> Superview.CenterX [ 0 const, 1 multiplier]  
FOR LANDSCAPE: it remains the same ^^

``LOWER GRAY VIEW``  
Trailing —> Superview.trailing [ 0 const, 1 multiplier]  
Leading —> Superview.leading [0 const, 1 multiplier]  
Height —> Superview.height [0 const, 0.5 multiplier]  
Bottom —> Bottom Layout Guid.Top [0 const, 1 multiplier]

``START BUTTON IN LOWER GRAY VIEW``  
Center X —> Lower View.center X [ 0 const, 0.5 multipler]  
Center Y —> Lower View.center Y [ 0 const, 1 multiplier]

``PAUSE BUTTON IN LOWER GRAY VIEW``  
Center X —> Lower View.Center X [0 const, 1.5 multipler]  
Center Y —> Lower View.Center Y [0 const, 1 multipler]  
  
Regarding autolayout and date picker  

https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/UIKitUICatalog/UIDatePicker.html#//apple_ref/doc/uid/TP40012857-UIDatePicker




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