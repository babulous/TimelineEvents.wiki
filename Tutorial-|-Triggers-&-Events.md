Functions that are meant to be used inside of Timelines are called "events." There's no special structure of anything associated with events other than that they use the Event API, this means any functions in the `TL.Event` or `TL.Trigger` namespaces, or the functions `TL.Step()` and `TL.Current()`. Using this API outside of a timeline will result in an error. That said, no setup is needed to write events, it's about how you intend to use them, not how you make them.

Here's an event that will move an entity in the format `entity = { X = [number], Y = [number] }` to a position by a given speed.

```lua
function MoveEvent(entity, x, y, speed)
  local dx, dy = x - entity.X, y - entity.Y
  local len    = math.sqrt(dx * dx + dy * dy)
  local nx, ny = dx / len, dy / len
  local vx, vy = nx * speed, ny * speed

  local ex, ey = entity.X, entity.Y
  while ex ~= x and ey ~= y do
    if x > ex then ex = math.min(ex + vx, x)
    else           ex = math.max(ex + vx, x) end
    if y > ey then ey = math.min(ey + vy, y)
    else           ey = math.max(ey + vy, y) end
    entity.X, entity.Y = ex, ey
    TL.Step() -- because we call TL.Step(), this function is referred to as an "event."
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

Note that I'm using a while loop and checking for the trigger's conditions before `TL.Step()` is called for the first time, this is necessary for triggers to behave properly.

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
function TriggerOnMouseHover(l, t, w, h)
  TL.CheckInfiniteLoop()
  local r, b = l + w, t + h
  local x, y = love.mouse.getPosition()
  while not (x >= l and x <= r and y >= t and y <= b) do
    TL.Step()
    x, y = love.mouse.getPosition()
  end
end
```

As best practice all of your events and triggers should be named as such, either contained inside a namespace titled "Event" and "Trigger" respectively, or in the function name itself. If you're ever confused about whether an event is a trigger or not, as a general rule, triggers do not modify the program state and events usually do.

A special property of triggers that are correctly written is their ability to be used in the `TL.Peek(trigger)` function. This function lets you check to see if a trigger activated this frame without stopping the execution of the timeline. In fact, `TL.Peek()` isn't even an event, meaning you can call it outside of timelines!

```lua
function love.update(dt)
  if TL.Peek(TL.Trigger.KeyPressed) then
    print(TL.GetPeekResults())
  end
end
```