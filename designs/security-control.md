# Security Control

**Repo:** [ha-security-control](https://github.com/Bruiserbaum/ha-security-control)

## Problem

Motion downstairs at night should wake me gently and show me what's going on. Motion while we're home in the day should at most ping a phone. The right response depends on the alarm mode.

## Approach

- **Zones** of sensors (motion, doors, Frigate occupancy) with cameras.
- A **level per Alarmo mode**:
  - notice: phones with a snapshot
  - alert: plus spoken on the master bedroom speakers via Sound & Notifications, a lamp turned red, and the camera on a display
  - alarm: plus the alarm is triggered
- Lights are restored exactly afterwards (a timer, All clear from the phone, or disarming).
- A cooldown per zone; repeats only get through when the level goes up.

## My setup

Alarmo, Frigate occupancy sensors, motion sensors downstairs, Sound & Notifications speaker groups, and a Companion app on each phone.
