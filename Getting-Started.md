### Purpose

### Setting up

TLE needs to hook into LOVE's callbacks in order for many of it's built in triggers to function. For convenience, you can write this inside of your `love.load()` function.

```lua
function love.load()
  TL.Attach() -- automatically hook into love's callbacks
end
```

And that's all the initializing that TLE needs for you to get started!

### Making Timelines

Timelines are designed as objects. To construct a new Timeline object, you can call the `TL(run, args...)` namespace directly. The constructor requires a `run` function, or callable table. If you want, you can pass in arguments for your `run` function into the constructor too.

Here's a hello world example. It will print hello world, wait a second, then say goodbye.

```lua
  my_timeline = TL(function() 
    print("Hello world!")
    TL.Event.Wait(1)
    print("Goodbye!")
  end)
```

### Using Timelines

todo

### Calling order of branches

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

I think you get the point. Keep in mind that these branches won't be created until `timeline` is updated for the first time, timelines don't initialize immediately on construction.