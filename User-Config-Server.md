You can find the Server-side User Config file in `[World Save Location]\Storage\2656470280.sbm_Pocket Shield\ServerConfig.xml`.\
Most values are not clamped, so setting them to an out-of-range value may break things.\

Commands can be batched together and will be executed in order of appearance. `Server` command is required, but its order does not matter.
`/PShield Server [command 1] [command 2]` works the same as `/PShield [command 1] Server [command 2]`.

# Terminology
- **Panel**: The HUD panel which display shield status.

# User Config list
| Config | ConfigVersion |
| :- | :- |
| XML | `<ConfigVersion>`: `string` |
| Chat Command | None |
| Value | Current: `1`. *Not Modifiable* |
| Description | User config file version. If this value doesn't match current value, a new config file will be created and it will try to copy over as much old config as possible. Old config file is also backed up. |

| Config | ConfigVersion |
| :- | :- |
| XML | `<LogLevel>`: `int` |
| Chat Command | None |
| Value Range | Default: `1` Min: `-1` Max: `5` |
| Description | Higher means more detailed log and bigger log file. Setting this to -1 will disable logging. Setting any value bigger than 5 have the same effect as 5.<br>This config applies to Server logging and Shield logging. |

| Config | ShieldUpdateInterval |
| :- | :- |
| XML | `<ShieldUpdateInterval>`: `int` |
| Chat Command | None |
| Value Range | Default: `6` Min: `1` |
| Description | Interval between Server update, measured in *game tick*. **60 ticks = 1 second**. Reduce this value may affect sim speed. |

| Config | ServerUpdateInterval |
| :- | :- |
| XML | `<ServerUpdateInterval>`: `int` |
| Chat Command | None |
| Value Range | Default: `3` Min: `1` |
| Description | Interval between Shield status update, measured in *game tick*. **60 ticks = 1 second**. Reduce this value may affect sim speed. |

| Config | SuppressAllShieldLog|
| :- | :- |
| XML | `<SuppressAllShieldLog>`: `bool` |
| Chat Command | None |
| Value Range | Default: `false` |
| Description | Suppress all Shield log. Mod will still generate an empty log file for each player. Recommending setting this to `true` if your server is combat-focused as Shield log file is huge. |








