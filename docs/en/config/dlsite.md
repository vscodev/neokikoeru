# DLsite Configuration

Corresponds to the `dlsite` section of the configuration file.

| Field              | Type   | Default              | Description                                                                                    |
|--------------------|--------|----------------------|------------------------------------------------------------------------------------------------|
| `locale`           | string | `"zh-CN"`            | Language used when requesting metadata from DLsite. Options: `ja-JP`, `en-US`, `zh-CN`, `zh-TW`. |
| `covers_dir`       | string | `<data directory>/covers` | Cache directory for cover images.                                                          |
| `clean_work_title` | bool   | `true`               | Whether to strip segments fully wrapped in brackets at the start and end of a work title.        |
| `proxy_url`        | string | `""`                 | Internal parameter; regular users should ignore it.                                              |
| `proxy_secret`     | string | `""`                 | Internal parameter; regular users should ignore it.                                              |

- `clean_work_title` removes decorative bracketed segments at the beginning and end of names like
  `【早期購入特典】Work Title(CV: xxx)`, making titles tidier. It only handles brackets that **fully wrap the start or end** and
  never removes bracketed content in the middle of a title; if stripping leaves an empty result, the original title is kept.
  Turn it off to keep titles exactly as DLsite displays them.
