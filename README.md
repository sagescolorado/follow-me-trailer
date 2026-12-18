# Follow-Me Robotic Trailer

**Status:** Design · **Category:** Robotics

Powered dolly that follows a person using UWB or AprilTag tracking.

## Hardware
- Raspberry Pi 4
- Pololu A-Star 32U4 Robot Controller
- 2 UWB anchors + wearable tag (proposed)

## Software
- Python tracking + serial motor commands

## Features
- AprilTag vs UWB vs hybrid tracking evaluation

## Next steps
- [ ] Pick tracking approach and prototype

## Code
Source runs on: **Pi 4**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh follow-me-trailer /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
