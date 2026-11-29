# Sound & Notifications

**Repo:** [ha-sound-notifications](https://github.com/Bruiserbaum/ha-sound-notifications)

## Problem

Talking to the whole house, hearing when a door opens, knowing who's at the door, and putting music on everywhere each needed its own automations, and the built-in *broadcast* didn't cover media players or a follow-up question.

## Approach

- **Announce by voice.** *"announce …"* (its own word, so it never clashes with the built-in *broadcast*) speaks on every speaker except the one you asked. Just *"announce"* makes the satellite ask what to say. *"announce to upstairs …"* targets a speaker group.
- **Speaker groups** (Upstairs, Kitchen…) usable by voice, service, and dashboard.
- **Alerts** for doors, garage, locks and motion with ready-made phrases (*Front door opened*), a cooldown, and quiet hours that send to phones only.
- **Frigate camera alerts** from MQTT events: cameras, objects, zones, a snapshot on the phone that opens the clip.
- **Whole-house music** via Music Assistant, joined in sync where possible, by voice (*"play … throughout the house"*) or dashboard.

## My setup

- Assist voice satellites plus Google / Nest speakers.
- Frigate on MQTT with the Frigate integration.
- Music Assistant.
- Phones with the Home Assistant Companion app.

## Ideas / backlog

- Announcement volume (raise, speak, restore).
- Replay the actual recording instead of re-speaking the transcribed words.
- Doorbell press as an alert source with a chime sound.
- Tie quiet hours to Day & Night Lighting's night mode.
