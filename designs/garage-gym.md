# Garage Gym

**Repo:** [ha-garage-gym](https://github.com/Bruiserbaum/ha-garage-gym)

## Problem

A garage gym in winter: the heater (on a switch) should keep it from freezing, never run it hot, and have it warm by an early workout without running all night. The ice bath pump and sauna should only run part of the day.

## Approach

- **Freeze protection** (on below 35°F, off at 40°F) and an **overheat cutoff** (65°F) that always wins.
- **Workout warm-up**: works out when to start from the learned heat-up rate, so it's warm at workout time, then holds it for the session.
- Safety: the heater stays off with no sensor reading, and rests after a maximum run time.
- Hand changes are respected until the situation changes.
- **Timers** for the ice bath pump, sauna and so on: daily windows, days, an optional sensor condition, and a maximum run.

## My setup

A switched heater, a Zigbee temperature sensor in the garage, an ice bath pump, and a sauna on smart plugs.
