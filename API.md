# Ship Wheel API

Ship Wheel lets other modules embed the wheel into their own windows. The embedded wheel is independent of the main one: no mileage plaque, no leaderboard, and it never rotates tokens by itself. Your module gets the value and decides what to do with it.

Every feature is an option and off by default, so the simplest case stays simple:

```js
const wheel = game.modules.get("ship-wheel").api.createWheel(container, {
  onChange: (value) => console.log(value)
});
```

## Getting the API

```js
Hooks.once("shipWheel.ready", (api) => {
  // The API is ready and the skin list is loaded
});

// or at any time after the "ready" hook
const api = game.modules.get("ship-wheel")?.api;
```

Add Ship Wheel to `relationships.requires` (or `recommends`) in your `module.json`.

## `api.createWheel(container, options)`

Inserts a wheel into `container` (any `HTMLElement`) and returns a wheel object.

### Value

| Option | Default | Description |
|---|---|---|
| `value` | `0` | Starting value |
| `min`, `max` | no limit | Value limits. At a limit the wheel stops turning |
| `wrap` | `false` | Circular value: past `max` it continues from `min` (359° → 0°). Needs both `min` and `max` |
| `snap` | none | Fixed positions every `snap` units, counted from `min` (or from 0). After release the wheel settles on the nearest one |
| `ratio` | `1` | Wheel degrees per unit of value. `ratio: 5` makes the wheel turn 5 times more than the value: a heavy helm |

### Input

| Option | Default | Description |
|---|---|---|
| `step` | `snap`, or `1` | Arrow key step |
| `largeStep` | `step × 10` | Shift + arrow step |
| `inertia` | `false` | Keep spinning after a fast release |
| `friction` | same as the main wheel | How quickly inertia slows down. Lower means longer spins |
| `disabled` | `false` | No input, wheel is dimmed |
| `readOnly` | `false` | No input, wheel looks normal. For showing someone else's wheel |

Controls: drag with the mouse, pen or finger. When focused, ←/→ (or ↓/↑) change the value by `step`, Shift + arrow by `largeStep`, Home/End jump to `min`/`max` (not with `wrap`). For screen readers the wheel is a slider (`role="slider"` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax`).

### Look and sound

| Option | Default | Description |
|---|---|---|
| `size` | `160` | Size in pixels, or `"auto"` to fill the container's width and stay round |
| `skin` | player's choice | Skin id (see `api.getSkins()`). By default, the skin the player chose for the main wheel |
| `image` | from skin | Your own wheel image path. Overrides `skin` |
| `sound` | `true` | `true` plays the skin's click, `false` is silent, a path plays your own sound |
| `odometer` | `false` | Count turns into the player's mileage |

### Callbacks

| Option | Arguments | When |
|---|---|---|
| `onStart` | `(value)` | The player grabs the wheel |
| `onInput` | `(value, { delta, source })` | Every change while turning. `delta` is the change since the previous call; `source` is `"pointer"`, `"keyboard"`, `"inertia"` or `"snap"` |
| `onChange` | `(value, { from })` | Once per movement, when the wheel has fully stopped: after release, after inertia and settling on a fixed position, or after a key press. Only if the value changed. `from` is the value before the movement |
| `onEnd` | `(value)` | The wheel has fully stopped after being grabbed. Exactly one `onEnd` for every `onStart`, even if the value didn't change or the wheel was disabled mid-turn |

Grabbing a wheel that is still spinning continues the same movement: no second `onStart`, and a single `onChange` with `from` set to where the first push started. Key presses don't call `onStart`/`onEnd`.

### Wheel object

| Member | Description |
|---|---|
| `element` | The wheel's root element |
| `getValue()` | Current value. Not rounded: round it yourself if you need whole numbers |
| `setValue(value, { animate })` | Set the value. `animate: true` turns the wheel smoothly. Never calls callbacks |
| `setLimits(min, max)` | Change limits. Pass `null` for no limit. The current value is clamped |
| `setDisabled(disabled)` | Enable or disable input (dimmed) |
| `setReadOnly(readOnly)` | Enable or disable input (not dimmed) |
| `destroy()` | Remove the wheel and its event listeners. Call it when your window closes |

## `api.getSkins()`

Returns `[{ id, label }]`: the available skins with names in the current Foundry language.

## Hooks

| Hook | Arguments | When |
|---|---|---|
| `shipWheel.ready` | `api` | The API is ready and the skin list is loaded |

## Recipes

### A turn with limits that depend on the ship

```js
const wheel = api.createWheel(el, {
  min: -70, max: 70,
  onInput: (value) => label.textContent = `${Math.round(value)}°`
});

applyButton.onclick = () => ship.turn(Math.round(wheel.getValue()));
cancelButton.onclick = () => wheel.setValue(0, { animate: true });

// The ship slowed down
wheel.setLimits(-30, 30);
```

### Compass heading 0–360°

```js
api.createWheel(el, {
  min: 0, max: 360, wrap: true,
  value: ship.heading,
  onChange: (heading) => ship.setHeading(Math.round(heading))
});
```

### Engine telegraph with fixed positions

```js
const positions = ["Full astern", "Half astern", "Stop", "Half ahead", "Full ahead"];
api.createWheel(el, {
  min: -90, max: 90, snap: 45,
  onChange: (value) => ship.setSpeed(positions[Math.round((value + 90) / 45)])
});
```

### Wheel of fortune

```js
const sectors = 12;
api.createWheel(el, {
  inertia: true, friction: 1.5, size: 240,
  image: "modules/my-module/fortune-wheel.webp",
  onChange: (value) => {
    // Normalise the total turn to one rotation and pick the sector
    const angle = ((value % 360) + 360) % 360;
    announce(Math.floor(angle / (360 / sectors)));
  }
});
```

### Rotating a tile relative to its current angle

```js
api.createWheel(el, {
  onInput: (value, { delta }) => tile.document.update({ rotation: tile.document.rotation + delta })
});
```

For real use, throttle document updates: `onInput` fires on every pointer move.

### Showing another player's wheel

Sync the value through your own socket and display it read-only:

```js
const mirror = api.createWheel(el, { readOnly: true });
socket.on("wheel", (value) => mirror.setValue(value, { animate: true }));

// On the player's side
api.createWheel(el, { onInput: (value) => socket.emit("wheel", value) });
```

### Locking the wheel while another player turns it

```js
const wheel = api.createWheel(el, {
  onStart: () => socket.emit("wheel-lock", game.user.id),
  onEnd: () => socket.emit("wheel-unlock")
});
socket.on("wheel-lock", (userId) => wheel.setDisabled(userId !== game.user.id));
socket.on("wheel-unlock", () => wheel.setDisabled(false));
```
