# Heatrol

Arduino library for ESP8266 to control electric heaters through their pilot wire (*fil pilote*). One `Heatrol` instance drives one zone with two digital pins.

**Status:** used by [heatrol_hub_esphome](https://github.com/tutilus/heatrol_hub_esphome), the firmware that runs on the board. It replaces [HeatZ](https://github.com/tutilus/HeatZ), without its built-in timer: scheduling is left to the caller.

## Orders

| Order | Meaning | `pin1` | `pin2` |
|---|---|---|---|
| `CONFORT` | Comfort | LOW | LOW |
| `HORSGEL` | Frost protection (default) | HIGH | LOW |
| `ARRET` | Off | LOW | HIGH |
| `ECO` | Eco | HIGH | HIGH |

Each pin drives one half-wave of the pilot wire signal, through an external circuit. **Never connect the pilot wire directly to the ESP8266: it carries mains voltage.**

## Installation

With PlatformIO:

```ini
lib_deps = https://github.com/tutilus/heatrol.git
```

## Usage

```cpp
#include <Arduino.h>
#include <heatrol.h>

Heatrol heater;

void onOrderChange(Heatrol* h) {
  Serial.println(h->getName() + ": " + h->getOrderLabel());
}

void setup() {
  Serial.begin(115200);
  heater.onChange(onOrderChange);
  heater.begin(D1, D2, HORSGEL, "bedroom"); // applies the default order
  heater.setOrder(ECO);
}

void loop() {}
```

## API

| Function | Description |
|---|---|
| `begin(pin1, pin2[, defaultOrder][, name])` | Set up the pins and apply the default order (`HORSGEL` if omitted) |
| `setOrder(order)` | Apply an order |
| `toDefault()` | Go back to the default order |
| `setDefaultOrder(order)` | Change the default order, without applying it |
| `setName(name)` | Rename the zone |
| `getOrder()`, `getOrderLabel()` | Current order |
| `getDefaultOrder()`, `getDefaultOrderLabel()` | Default order |
| `isDefaultOrder()` | `true` if the current order is the default one |
| `getName()` | Name of the zone |
| `onChange(callback)` | Called on each `setOrder()`. **The callback is shared by all instances** |

## License

[MIT](LICENSE)
