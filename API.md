# Ship Wheel API

Ship Wheel lets other modules embed the wheel into their own windows. The embedded wheel is independent of the main one: no mileage plaque, no leaderboard, and it never rotates tokens by itself. Your module gets the value and decides what to do with it.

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

| Option | Default | Description |
|---|---|---|
| `value` | `0` | Starting value |
| `min`, `max` | no limit | Value limits. At a limit the wheel stops turning |
| `ratio` | `1` | How many degrees the wheel turns per unit of value. `ratio: 5` means a full wheel turn changes the value by 72 |
| `step`, `largeStep` | `1`, `10` | Keyboard step for arrows and for Shift + arrows |
| `size` | `160` | Wheel size in pixels |
| `skin` | player's choice | Skin id (see `api.getSkins()`). By default, the skin the player chose for the main wheel |
| `sound` | `true` | Play the skin's click sound |
| `odometer` | `false` | Count turns into the player's mileage |
| `disabled` | `false` | Start disabled |
| `onInput(value)` | — | Called on every change while dragging or on a key press |
| `onChange(value)` | — | Called once when the player releases the wheel, or after a key press, if the value changed |

Controls: drag with the mouse, pen or finger; when focused, ←/→ (or ↓/↑) change the value by `step`, Shift + arrow by `largeStep`, Home/End jump to `min`/`max`. For screen readers the wheel is a slider (`role="slider"` with `aria-valuenow`, `aria-valuemin`, `aria-valuemax`).

### Wheel object

| Member | Description |
|---|---|
| `element` | The wheel's root element |
| `getValue()` | Current value. Not rounded: round it yourself if you need whole degrees |
| `setValue(value)` | Set the value. Doesn't call `onInput`/`onChange` |
| `setLimits(min, max)` | Change limits. Pass `null` for no limit. The current value is clamped |
| `setDisabled(disabled)` | Enable or disable the wheel |
| `destroy()` | Remove the wheel and its event listeners. Call it when your window closes |

## `api.getSkins()`

Returns `[{ id, label }]`: the available skins with names in the current Foundry language.

## Hooks

| Hook | Arguments | When |
|---|---|---|
| `shipWheel.ready` | `api` | The API is ready and the skin list is loaded |

## Example: a turn with ±70° limits

```js
const api = game.modules.get("ship-wheel")?.api;
const label = html.querySelector(".turn-label");

const wheel = api.createWheel(html.querySelector(".turn-wheel"), {
  min: -70,
  max: 70,
  size: 140,
  onInput: (value) => {
    const degrees = Math.round(value);
    label.textContent = degrees === 0 ? "Straight" : `${degrees > 0 ? "Right" : "Left"} ${Math.abs(degrees)}°`;
  }
});

// "Apply" button
applyButton.addEventListener("click", () => ship.turn(Math.round(wheel.getValue())));

// "Cancel" button
cancelButton.addEventListener("click", () => wheel.setValue(0));

// When the window closes
wheel.destroy();
```
