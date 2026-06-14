# Build and Version Metadata

## `GetVersionInfo`

```c
char *GetVersionInfo(void);
```

Example:

```json
{
  "codeVersion": 12,
  "version": "v26.3.27",
  "releaseDate": "2026-06-15 03:00:00 +0330"
}
```

| Field | Meaning |
| --- | --- |
| `version` | Upstream Xray release tag |
| `releaseDate` | Build timestamp in Tehran time |
| `codeVersion` | GitHub Actions run number |

The release pipeline injects these values into every architecture at build
time. Include them in support reports and crash diagnostics.
