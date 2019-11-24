## Purpose

The motivation behind using coroutines in this way was to make writing cutscene code much easier. This way, we can write the events of a cutscene in the order they happen.

A crude example:

```
walk_over_to_other_character()
say_something()
dramatic_pause()
run_away()
```

And the events would play out in that order.

Beyond that, TLE is also useful for writing complex animations, listening for a sequence of events like a cheat code, and probably more. Any time there's stuff happening over time, that's where TLE will be useful.

## Setting up

TLE needs to listen LOVE's callbacks in order for many of it's built in triggers to function. TLE mirrors all of the necessary callbacks in the `TL` namespace (i.e. `TL.keypressed()`). You can call them manually if you want, but for convenience, you can write this inside of your `love.load()` function to set it all up automatically.

```lua
local TL = require 'timeline'
function love.load()
  TL.Attach() -- automatically hook into love's callbacks
end
```

And that's all the initializing that TLE needs for you to get started!

## Making Timelines

Timelines are designed as objects. To construct a new Timeline object, you can call the `TL(run, args...)` namespace directly. The constructor requires a `run` function, or callable table. If you want, you can pass in arguments for your `run` function into the constructor too.

Here's a hello world example. It will print hello world, wait a second, then say goodbye.

```lua
my_timeline = TL(function() 
  print("Hello world!")
  TL.Trigger.Wait(1)
  print("Goodbye!")
end)
```

## Using Timelines

Timelines need to be updated. Timeline updates are called "steps" in the library. Updating looks like this.

```lua
function love.update(dt)
  my_timeline:Step()
end
```

After our hello world example prints out "Goodbye" the timeline dies. If a timeline finishes then `timeline:Step()` will return `false`. However, you can also check by calling `timeline:IsDone()`, or by calling `timeline:GetStatus() == "Dead"`. Let's modify this example to delete our `my_timeline` object after it's done.

```lua
function love.update(dt)
  if my_timeline then
    my_timeline:Step()
    if my_timeline:IsDone() then
       my_timeline = nil
    end
  end
end
```

If your `run` function returns results, you can collect them by calling `timeline:GetResults()`.

Another way of updating timelines is to let TLE update them automatically using the `TL.Do(run, args...)` function. This is probably a cleaner way of doing our hello world example. Here's what the whole program would look like.

```lua
local TL = require 'timeline'
function love.load()
  TL.Attach()
  TL.Do(function()
    print("Hello world!")
    TL.Trigger.Wait(1)
    print("Goodbye!")
  end)
end
```

## Calling order of branches

Timelines are recursive structures, they have a list of branches which may have their own branches and so on. The parent is updated first, then it's branches are updated in the order they were created, if a branch has branches of it's own, it will update it's branches as part of it's own update until moving onto the next branch in it's parent timeline. When a branch is created by `TL.Event.Branch(run)` it updates immediately, but branches created by `timeline:Branch(run)` will wait until the next `timeline:Step()` to update for the first time.

The number represents the order this branch is called in.

```lua
timeline = TL(function() -- 1
  TL.Event.Branch(function() -- 2
    TL.Event.Branch(function() end) -- 3
  end)
  TL.Event.Branch(function() end) -- 4
end
```

Complex example

```lua
timeline = TL(function() -- 1
  TL.Event.Branch(function() -- 2
    TL.Event.Branch(function() end) -- 3
    TL.Event.Branch(function() end) -- 4
  end)
  TL.Event.Branch(function() end) -- 5
  TL.Event.Branch(function() -- 6
    TL.Event.Branch(function()  -- 7
      TL.Event.Branch(function() end) -- 8
      TL.Event.Branch(function() end) -- 9
    end)
    TL.Event.Branch(function() end) -- 10
    TL.Event.Branch(function() end) -- 11
  end)
end)
```

I think you get the point.

Keep in mind that these branches won't be created until `timeline` is updated for the first time, timelines don't initialize immediately on construction unless they are created with `TL.Event.Branch(run)`. This means timelines created with `TL(run)` or `timeline:Branch(run)` will wait until the first `timeline:Step()` to initialize.

## Some more examples

Konami code trigger

```lua
todo
```

Console chat with user

```lua
todo
```