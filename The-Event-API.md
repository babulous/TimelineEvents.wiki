The event API includes all of the functions inside of TimelineEvents that MUST be called within a timeline. If you call any of the functions on this page outside of a timeline TLE will return an error.

## The API

```lua
TL.Step()
```

This function is the heart of events. It's job is simple, it will stop execution for one frame, or until the next time `timeline:Step()` is called.
<br/> 
<br/> 

```lua
TL.Current()
```

This function will simply return the timeline object that is currently running.