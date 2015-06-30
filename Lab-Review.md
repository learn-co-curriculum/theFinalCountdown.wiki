##Lab Review

* In creating the ``FISTimer`` object class (per the instructions, it states "Your timer should be it's own class.")
1. Create the ``FISTimerProtocol`` which must conform to the ``<NSObject>`` protocol.  It will have one ``@required`` method to be implemented.  It will look like this (this can be placed in the ``FISTimer.h`` file, above the ``@interface`` section for the ``FISTimer class.

```obj-c
@protocol FISTimerProtocol <NSObject>

@required

-(void)didUpdateWithTimeInterval:(NSTimeInterval)interval;

@end
```