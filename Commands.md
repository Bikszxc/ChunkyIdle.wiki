# Commands

All Chunky Idle commands require operator permission level 2. Run them in-game as an operator or from the server console.

| Command | Description |
| --- | --- |
| `/chunkyidle status` | Shows loaded settings and the current automation state. In-game, setting labels include hover descriptions. |
| `/chunkyidle reload` | Validates and reloads the YAML configuration. If it is invalid, the last working settings remain active. |
| `/chunkyidle toggle` | Turns player-based automation off or on and saves the setting. |

When automation is turned off, running Chunky tasks continue and tasks already paused by Chunky Idle stay paused. Player joins will not automatically pause running tasks while automation is off. Turning automation back on does not start a task.

See [Configuration](Configuration) for the available settings.
