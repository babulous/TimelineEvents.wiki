### Purpose

### Setting up

### Making Timelines

### Using Timelines

### Calling order of branches

Timelines are recursive structures, they have a list of branches which may have their own branches and so on. The parent is updated first, then it's branches are updated in the order they were created, if a branch has branches of it's own, it will update it's branches as part of it's own update until moving onto the next branch in it's parent timeline. When a branch is created by `TL.Event.Branch(run)` it updates immediately, but branches created by `timeline:Branch(run)` will wait until the next `timeline:Step()` to update for the first time.

Here's a graph representing a timeline structure, the number represents the order it's called.

```
1
|    \    \
2,    5,   6
| \        | \ \
3, 4       7, 8, 9
```

Code would look like this.
```lua
timeline = TL(function()
  TL.Event.Branch(function() 
    TL.Event.Branch(function() end)
    TL.Event.Branch(function() end)
  end)
  TL.Event.Branch(function() end)
  TL.Event.Branch(function() 
    TL.Event.Branch(function() end)
    TL.Event.Branch(function() end)
    TL.Event.Branch(function() end)
  end)
end)
```