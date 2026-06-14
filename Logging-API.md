# Logging API

Configure logging before starting the runtime.

## `SetLogOutput`

```c
void SetLogOutput(char *path);
```

Sets both Xray access and error log paths. The directory must exist and be
writable. An empty path does not clear previous configuration.

## `SetLogLevel`

```c
void SetLogLevel(char *level);
```

Common levels:

- `debug`
- `info`
- `warning`
- `error`
- `none`

## Production Guidance

- Prefer `warning` or `error`.
- Rotate logs outside the library.
- Restrict filesystem permissions.
- Do not upload logs containing credentials or share URIs.
- Record `GetVersionInfo` in sanitized support bundles.
