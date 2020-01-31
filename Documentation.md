### Setting up

```lua
TL.Attach()
```

TLE uses love's callbacks to test some of the conditions for it's built in triggers. This function will automatically attach all the necessary functions to love's callbacks without replacing your code. Just call this function inside of your `love.load()` callback. If you don't want that for whatever reason you can call the callbacks below in your own code, which mirror love's callbacks.

```lua
TL.update(...)
TL.mousepressed(...)
TL.mousereleased(...)
TL.mousereleased(...)
TL.wheelmoved(...)
TL.mousefocus(...)
TL.focus(...)
TL.resize(...)
TL.visible(...)
TL.joystickpressed(...)
TL.joystickreleased(...)
TL.joystickadded(...)
TL.joystickremoved(...)
TL.joystickaxis(...)
TL.joystickhat(...)
TL.gamepadpressed(...)
TL.gamepadreleased(...)
TL.gamepadaxis(...)
TL.keypressed(...)
TL.keyreleased(...)
TL.textinput(...)
```

### Basic functions

```lua
timeline = TL.Do(run, args...)
```

Create a new timeline (exactly as you would to the timeline constructor), but let TLE update it automatically. `run` must be a function or callable table. You can also pass in arguments for the run function if you like. Returns the created `timeline`. 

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
success, results... = TL.Peek(trigger)
```

Peek at the results of a trigger without stopping execution. Returns a boolean `success` as it's first result, and whatever the if `success` is `true` then it also returns whatever the trigger returned. This function can be called outside of timelines.
<br/><br/>

```lua
results... = TL.GetPeekResults()
```

Get whatever results were returned by the last `TL.Peek(trigger)` call.
<br/><br/>

```lua
success = TL.DidPeekTrigger()
```

Get whether or not the last `TL.Peek(trigger)` call triggered or not.

## The Timeline Object

```lua
timeline = TL(run, args...)
```

Create a new Timeline. `run` is a function or callable table to be used for timeline execution, `args...` is whatever arguments you want to give to `run`.

```lua
is_alive = timeline:Step()
```

Update a timeline. Returns a boolean `true` if the timeline is still running or `false` if the timeline has finished.

```lua
timeline = timeline:Branch(run, args...)
```

Create a new child timeline from outside of timeline execution (see TL.Event.Branch). Branches will update along with the timeline when `Timeline:Step` is called. The calling order of branches is the order they were added, if a branch has it's own subbranches then the subbranches will be called before the next branch in it's parent. Branches created with `Timeline:Branch` will initialize the next time `Timeline:Step` is called. 

Returns the branch's `timeline` object.

```lua
status = timeline:GetStatus()
```

Get the `status` string of a timeline. The statuses are as follows:

- `Running` when a timeline is currently in execution
- `Delegating` when a timeline is running it's branches
- `Suspended` when a timeline is not running, but has execution left
- `Dead` when a timeline has finished execution

```lua
is_running = timeline:IsRunning()
```

Returns boolean whether or not a timeline `is_running` or not, this includes when the timeline's status is `"Delegating"`.

```lua
is_done = timeline:IsDone()
```

Returns boolean `is_done` if a timeline's status is `"Dead"`.

```lua
has_results = timeline:HasResults()
```

Returns boolean `has_results` from a finished timeline stating whether or not the timeline's run function has returned any results at the end.

```lua
results... = timeline:GetResults()
```

Return the `results`, if any, of a finished timeline.
 
```lua
for branch in timeline:Branches()
```

Iterate through all of a timeline's `branch` Timeline objects in their respective order (does not include subbranches).

```lua
timeline:Pause()
```

Pause a timeline, this will ignore any calls to `Timeline:Step` until the timeline is unpaused.

```lua
timeline:Unpause()
```

Unpause a timeline.

```lua
is_paused = timeline:IsPaused()
```

Returns boolean `is_paused` on whether or not a timeline has been paused.

```lua
timeline:Die()
```

Kill a timeline, this will automatically kill all of a timeline's branches and subbranches as well. The timeline's status will be set to `"Dead"` after calling this function.

```lua
timeline:KillBranches()
```

Kill all of a timeline's branches and, subsequently subbranches too.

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
<br/><br/>

```lua
TL.Event.Branch(run)
```