# URI Parsers

All parser functions return allocated UTF-8 JSON. On failure they return an
allocated empty string. Release both successful and empty results with
`FreeCString`.

## `Parse`

```c
char *Parse(char *optionsJSON);
```

Recommended entry point. It detects:

- `vless://`
- `vmess://`
- `trojan://`
- `ss://`

## Protocol-Specific Functions

```c
char *ParseVless(char *optionsJSON);
char *ParseTrojan(char *optionsJSON);
char *ParseVmess(char *optionsJSON);
char *ParseShadowsocks(char *optionsJSON);
```

Use these when the protocol is already known.

## Minimal Input

```json
{
  "uri": "vless://..."
}
```

Default local inbounds:

- HTTP: `10809`
- SOCKS: `10808`

## Output

Generated configuration normally contains:

- HTTP and SOCKS inbounds
- Main outbound tagged `Proxy`
- Freedom outbound tagged `Direct`
- Blackhole outbound tagged `Reject`
- Optional DNS and routing rules

See [Parser Options](Parser-Options) and [Transport Support](Transport-Support).
