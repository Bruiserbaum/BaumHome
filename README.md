# BaumHome

My Home Assistant designs: the things I customize for my own home, packaged so anyone (including future me) can install them.

## Catalog

| Design | Type | What it does | Get it |
|---|---|---|---|
| **Remote Comfort** | Integration | HVAC control built around remote days, office days, sleep, the weather forecast, and zone balancing on a shared HVAC unit. | [ha-remote-comfort](https://github.com/Bruiserbaum/ha-remote-comfort) · [design notes](designs/remote-comfort.md) |
| **Day & Night Lighting** | Integration | Dim, warm lights at night and bright white by day; motion sensors light the way at night and switch back off; "good night" / "good morning" by voice; a TV sleep timer. | [ha-day-night-lighting](https://github.com/Bruiserbaum/ha-day-night-lighting) · [design notes](designs/day-night-lighting.md) |
| **Sound & Notifications** | Integration | Whole-house announcements by voice ("announce …"), door and Frigate camera alerts on speakers and phones, and music throughout the house via Music Assistant. | [ha-sound-notifications](https://github.com/Bruiserbaum/ha-sound-notifications) · [design notes](designs/sound-notifications.md) |
| **Switch Control** | Integration | Label Zigbee button switches (ZHA or Zigbee2MQTT) and their buttons, and set single / double / hold actions per button. | [ha-switch-control](https://github.com/Bruiserbaum/ha-switch-control) · [design notes](designs/switch-control.md) |
| **Garage Gym** | Integration | Garage heater with freeze protection, an overheat cutoff and automatic warm-up before workouts; timers for an ice bath pump, sauna and more. | [ha-garage-gym](https://github.com/Bruiserbaum/ha-garage-gym) · [design notes](designs/garage-gym.md) |
| **Security Control** | Integration | Motion and Frigate sensors answered by alarm mode (Alarmo): phone notices, spoken alerts in the bedroom, red lights, camera on a display, or the alarm. | [ha-security-control](https://github.com/Bruiserbaum/ha-security-control) · [design notes](designs/security-control.md) |
| **Safe Updates** | Integration | Installs Home Assistant updates (add-ons, Marketplace integrations, Core, OS) in a nightly window, never without a backup from the last 48 hours, and makes one first if needed. | [ha-safe-updates](https://github.com/Bruiserbaum/ha-safe-updates) · [design notes](designs/safe-updates.md) |

## Layout

```
blueprints/
  automation/   Blueprints, importable straight from GitHub
  script/
designs/        One page per design: the problem, the approach, my setup
```

**Blueprints** live here. To import one, open it on GitHub, copy the URL, and use *Settings → Automations & scenes → Blueprints → Import blueprint*.

**Integrations** each get their own repo (`ha-<name>`). To install one, add **that repo's** link under **Settings → Marketplace → Add from link** (HACS on Home Assistant before 2026.11). A link to this repo, or to a page in it, won't work, because BaumHome holds only docs and blueprints. The Marketplace, like HACS before it, allows only one integration per repository, and a separate repo gives each one its own releases and issues. They're listed in the catalog above.

## Rule of thumb: blueprint or integration?

- **Blueprint:** a single trigger leads to an action, the only configuration is a few inputs, and there's no memory between runs.
- **Integration:** it needs state, lists of things (rooms, zones), its own entities and dashboard controls, or logic that's worth unit testing.

## Adding a design

1. Write `designs/<name>.md` covering the problem, what it does, and the hardware it assumes.
2. Build it, either as a blueprint in `blueprints/` or as a new `ha-<name>` repo using the same layout as `ha-remote-comfort`.
3. Add a row to the catalog.
