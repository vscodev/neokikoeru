# Proxy Configuration

Corresponds to the `proxy` section of the configuration file.

| Field     | Type     | Default | Description                                                                                                                                  |
|-----------|----------|---------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `enabled` | bool     | `false` | Whether to enable the proxy.                                                                                                                 |
| `url`     | string   | `""`    | Proxy server address, required when enabled, such as `http://127.0.0.1:7890`. Supports the `http`, `https`, `socks5`, and `socks5h` schemes. |
| `bypass`  | string[] | `[]`    | List of addresses that bypass the proxy.                                                                                                     |
