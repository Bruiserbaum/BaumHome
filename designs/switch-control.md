# Switch Control

**Repo:** [ha-switch-control](https://github.com/Bruiserbaum/ha-switch-control)

## Problem

A house full of Zigbee 2- and 4-button switches, each sending its own dialect of events. Setting them up meant one automation per switch, written against raw event payloads, and redoing it whenever a switch moved.

## Approach

- One **controller** per switch: a label, a room, the number of buttons, and per button a label plus single / double / hold actions (the normal action editor).
- Presses are read from ZHA events, Zigbee2MQTT event or action entities, or Hue event entities, so I don't have to decode payloads.
- A button map for odd devices, and a *Last press* sensor that shows exactly what arrived.
- Double-press detection for switches that don't report it themselves.
- An event entity per controller for anything custom.

## My setup

Tuya/Aqara/IKEA 2- and 4-button Zigbee switches.
