# Safe Updates

**Repo:** [ha-safe-updates](https://github.com/Bruiserbaum/ha-safe-updates)

> **Installing:** in Home Assistant, go to **Settings → Marketplace → Add from link**, paste `https://github.com/Bruiserbaum/ha-safe-updates`, and choose type **Integration**. Then download **Safe Updates** from the Marketplace and restart. This page is only the design notes, so the Marketplace can't install from this link.

## Problem

Too much time goes on clicking through the Updates page: add-ons, Marketplace integrations, Core, the OS. Doing it on a schedule would be easy, except that an update without a backup behind it is a gamble.

## Approach

- **No backup, no updates.** Nothing is installed unless a backup finished within the last 48 hours. If the last one is older, make one first (with the automatic backup settings) and only carry on if it succeeds.
- **A maintenance window**, by default every night 03:00–05:00. Updates run one at a time.
- **Let new versions settle.** A release is only installed once it's been out for 3 days, so the x.y.1 fix usually lands first.
- **Order:** add-ons, Marketplace integrations, (firmware, off by default), Supervisor, then Core *or* OS last, since they restart Home Assistant. After the restart the window carries on and checks the update took.
- **Restart after integration updates** so they actually load.
- **Never-update list** for things whose release notes I want to read first.
- **A summary** after each run, in Home Assistant and on my phone.

## My setup

- Home Assistant OS with the built-in Backup integration doing nightly automatic backups to an off-device location.
- Add-ons, plus my own integrations from the Marketplace.
- Zigbee firmware left manual.

## Ideas / backlog

- Read the release notes for "breaking change" and hold those for a human.
- Health check after a restart (integrations that failed to load) and a "something broke" alert.
- Count manual backups too (from the backup manager, not just the automatic-backup sensor).
- Restart only when an integration actually asks for it (repairs issue), not after every integration update.
