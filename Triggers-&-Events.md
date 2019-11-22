Functions that are meant to be used inside of Timelines are called "events." There's no special structure of anything associated with events other than that they use the Timeline API, this means any functions in the `TL.Event` or `TL.Trigger` namespaces, or the functions `TL.Step()` and `TL.Current()`. Using this API outside of a timeline will result in an error. That said, no setup is needed to write events, it's about how you intend to use them, not how you make them.

Here's an event that will move an entity left or right to a position by a given speed.

```lua
function MoveEvent(entity, x, y, speed)
  local dx, dy = x - entity.X, y - entity.Y
  local len    = math.sqrt(dx * dx + dy * dy)
  local nx, ny = dx / len, dy / len
  local vx, vy = nx * speed, ny * speed

  while entity.X ~= x and entity.Y ~= y do
    if x > entity.X then
      entity.X = math.min(entity.X + vx, x)
    else
      entity.X = math.max(entity.X + vx, x)
    end
    if y > entity.Y then
      entity.Y = math.min(entity.Y + vy, y)
    else
      entity.Y = math.max(entity.Y + vy, y)
    end
  end
end
```

Triggers are a specific type of event. Triggers are like your callbacks, they stop execution of the timeline until the required thing happens. Examples are input triggers like `TL.Trigger.OnKeyPress(k)`. Unlike any old event, triggers have a little bit of a format to them. 

Triggers typically look like this.

```lua
function MyTrigger()
  TL.CheckInfiniteLoop()
  while not are_trigger_conditions_met() do
    TL.Step()
  end
end
```

All triggers should start with the line `TL.CheckInfiniteLoop()`, this is because triggers are expected to pass through if their conditions are already met when they are called. Speaking more technically, a trigger should not call `TL.Step()` if it's required conditions are already met on the frame it's first called. This means if I call a trigger in a loop and forget to call `TL.Step()` myself, then it will result in an infinite loop. The `TL.CheckInfiniteLoop()` function will return an error instead of freezing the program in case that happens.

Example of bad code.

```lua
while true do
  MyTrigger() -- error: infinite loop detected
  --TL.Step()
  -- program runs if you uncomment the above line
end
```

Here's an example trigger that will check to see if the mouse hovers inside of a rectangle.

```lua
function OnMouseHoverTrigger(l, t, w, h)
  TL.CheckInfiniteLoop()
  local r, b = l + w, t + h
  local x, y = love.mouse.getPosition()
  while not (x >= l and x <= r and y >= t and y <= b) do
    TL.Step()
    x, y = love.mouse.getPosition()
  end
end
```

As best practice all of your events and triggers should be named as such, either contained inside a namespace titled "Event" and "Trigger" respectively, or in the function name itself. If you're ever confused about whether an event is a trigger or not, as a general rule, triggers do not modify the program state and events might.
