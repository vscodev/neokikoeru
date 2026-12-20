# Configuration File

Neokikoeru always reads its configuration from `config.json` in the data directory:

```
<data directory>/config.json
```

### How the Data Directory Is Determined

| Scenario                    | Data directory                                  |
|-----------------------------|-------------------------------------------------|
| Official Docker image       | `/var/lib/neokikoeru`                           |
| Default on other platforms  | `neokikoeru` inside the user configuration directory |

Default locations by system:

- Linux: `$XDG_CONFIG_HOME/neokikoeru`, or `~/.config/neokikoeru` when `XDG_CONFIG_HOME` is not set
- macOS: `~/Library/Application Support/neokikoeru`
- Windows: `%AppData%\neokikoeru`
