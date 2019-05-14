### What kind of eye tracker do I need?
[Tobii Eye Tracker 4C](https://www.amazon.com/Tobii-Eye-Tracker-Game-changing-Peripheral-Streaming/dp/B01MAWPMXQ/ref=asc_df_B01MAWPMXQ/?tag=hyprod-20&linkCode=df0&hvadid=312140313579&hvpos=1o1&hvnetw=g&hvrand=4169529686986360698&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9031945&hvtargid=pla-404033802626&psc=1)

### Calibrating the eye tracker
Under the 'Eye Tracking' menu, make sure 'Control Mouse' is selected, and then select 'Calibrate'. Alternatively, use the voice commands in the [eye control module.](https://github.com/dwiel/talon_community/blob/master/misc/eye_control.py

### How do I click?
Click using voice commands in the [mouse module.](https://github.com/dwiel/talon_community/blob/master/misc/mouse.py) or by making a pop noise, [pop noise module here](https://github.com/dwiel/talon_community/blob/master/noise/pop.py).

### How can I adjust the velocity setting (move cursor more or less with head movements)?
Adjusting the velocity can be done by modifying the `eye_mouse.config.velocity` values, e.g. below where horizontal=150, vertical=225:
```
from talon_plugins import eye_mouse, Point2d
eye_mouse.config.velocity = Point2d(150, 225)
```

### Can I use eye tracking without voice?
Yes, some users will use foot pedals to click, or clickers on trackball or rollermouse.

### Can the eye tracker be used with one eye or a lazy eye?
Yes! There are separate gaze targets for each eye. It's also possible to mask out one eye so the other isn't even considered.

### Monitor Size
24" is the recommended size, but tobii will work with up to 27". 