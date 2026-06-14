# Traffic Statistics

Statistics are available only while the runtime is running.

## `GetTotalTraffics`

```c
char *GetTotalTraffics(void);
```

Returns cumulative bytes:

```json
{
  "uplink": 1048576,
  "downlink": 8388608
}
```

## `GetRealtimeSpeed`

```c
char *GetRealtimeSpeed(void);
```

Returns bytes per second:

```json
{
  "uplinkSpeed": 12500.4,
  "downlinkSpeed": 84000.2
}
```

The first call establishes a baseline and normally returns zero. Poll from one
task at a stable interval such as one second.

## Error Result

When stopped, the result includes:

```json
{"error":"server is not running"}
```

All returned strings must be released with `FreeCString`.
