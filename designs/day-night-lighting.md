# Day & Night Lighting

**Repo:** [ha-day-night-lighting](https://github.com/Bruiserbaum/ha-day-night-lighting)

> **Installing:** in Home Assistant, go to **Settings → Marketplace → Add from link**, paste `https://github.com/Bruiserbaum/ha-day-night-lighting`, and choose type **Integration**. Then download **Day & Night Lighting** from the Marketplace and restart. This page is only the design notes, so the Marketplace can't install from this link.

## Problem

Getting up at night means full-brightness white light in your face, or stumbling in the dark. Lights switched on at 2 a.m. stay on until morning. Lights dimmed for the night come back dim the next day. And the TV in the living room is often still on long after everyone's asleep.

## Approach

- **Two modes.** Night is dim and warm (brightness and warmth adjustable). Day is bright and white, on bulbs that support it.
- **Good night / good morning.** Said to Assist, pressed as a button, or at a set time. Saying it early switches straight away.
- **Weekend times.** Optional later night and morning times on days off (Saturday and Sunday by default). The night before a day off uses the late time too, so Friday and Saturday nights run late and Sunday night is back to normal.
- **Motion night-lights by zone.** Each zone is a set of motion sensors and the lights they turn on, for example the first floor, or upstairs except the main bedroom. Lights go off 45 minutes after the last motion, so nothing stays on all night.
- **Bedroom zones are day-only.** Motion lights a bedroom in the day, but never at night while someone's sleeping.
- **Light sensors per zone.** An optional lux sensor per motion zone: if the room is already bright, motion leaves the lights off. If it gets dark while someone's there, they come on.
- **Never-touch list** for lights nothing should ever change.
- **Fix lights as they come on.** At night, a light switched on by hand is pulled down to the night look. In the day, one that comes back still dim from last night is brightened. Scenes are left alone.
- **TV sleep timer.** An hour after good night, any TV still on is switched off.

## My setup

- Motion sensors in the hallways and on the stairs.
- A mix of tunable-white, colour and plain dimmable bulbs.
- Voice satellites running Home Assistant Assist.
- TVs as `media_player.*` entities.

## Ideas / backlog

- Use the sun or outdoor light level instead of a fixed time.
- Ramp up gradually at wake time (a sunrise alarm) in the bedroom, opt-in.
- A "guest" mode where the guest room is skipped like the main bedroom.
- Pause the TV timer if someone's still watching (recent remote activity).
