# V2Root Core Developer Wiki

V2Root Core packages Xray-core as a native C-compatible shared library built
specifically for V2Root-App and the V2Root ecosystem.

This Wiki documents the public ABI, ownership rules, runtime lifecycle,
configuration parsers, operational APIs, and production integration patterns.

## Start Here

1. [Quick Start](Quick-Start)
2. [Architecture](Architecture)
3. [Installation and Packages](Installation-and-Packages)
4. [ABI and Memory Ownership](ABI-and-Memory-Ownership)
5. [Runtime Lifecycle](Runtime-Lifecycle)

## Public APIs

- [Logging API](Logging-API)
- [Configuration Validation](Configuration-Validation)
- [Latency Testing](Latency-Testing)
- [Traffic Statistics](Traffic-Statistics)
- [Geo Asset Management](Geo-Asset-Management)
- [Build and Version Metadata](Build-and-Version-Metadata)
- [URI Parsers](URI-Parsers)
- [JSON to Share URI](JSON-to-Share-URI)

## Configuration

- [Parser Options](Parser-Options)
- [Routing and DNS](Routing-and-DNS)
- [Transport Support](Transport-Support)

## Language Integrations

- [C and C++](C-and-Cpp-Integration)
- [Python](Python-Integration)
- [C#](CSharp-Integration)
- [Dart and Flutter](Dart-and-Flutter-Integration)

## Production Guidance

- [Thread Safety](Thread-Safety)
- [Error Handling](Error-Handling)
- [Security](Security)
- [Production Checklist](Production-Checklist)
- [Compatibility Policy](Compatibility-Policy)

## Important Runtime Constraint

V2Root Core manages one process-global Xray instance. It provides local HTTP
and SOCKS proxy integration. It does not create or manage a TUN/VPN interface.

## Project Links

- [Repository](https://github.com/V2RayRoot/V2Root-Core)
- [Latest Release](https://github.com/V2RayRoot/V2Root-Core/releases/latest)
- [Automated Tests](https://github.com/V2RayRoot/V2Root-Core/tree/main/tests)
