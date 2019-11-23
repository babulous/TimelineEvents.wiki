```lua
dt = TL.GetDT()
```

Get the time between the last frame in seconds. This value is equivalent to the `dt` parameter in `love.update(dt)`
<br/><br/>

```lua
frame = TL.GetFrame()
```

Get the number of frames that have passed up to this point.
<br/><br/>

```lua
TL.Peek(trigger)
```
```lua
TL.GetPeekResults()
```
```lua
TL.DidPeekTrigger()
```
```lua
TL.Do(run)
```

## The Event API

The event API includes all of the functions inside of TimelineEvents that MUST be called within a timeline. If you call any of the functions on this page outside of a timeline TLE will return an error.<br/><br/>

```lua
TL.Step()
```

The heart of events. It's job is simple, it will stop execution for one frame, or until the next time `timeline:Step()` is called. <br/><br/> 

```lua
TL.Current()
```

Simply returns the timeline object that is currently running. <br/><br/>

```lua
TL.Event.Kill([index])
```

Kill a timeline relative to the currently running timeline based on `index`. A positive `index` returns an error. An `index` of `0` will kill the current timeline. The default value for `index` is `0`.<br/><br/>

```lua
TL.Event.Die()
```

Kill the currently running timeline. Equivelant to `TL.Event.Kill(0)`