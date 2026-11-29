# Vietnam Traffic Violation Lookup Bot (.NET)

A packaged .NET 6 Telegram bot for Vietnamese vehicle violation lookups. Its intended workflow follows the companion [Python project](https://github.com/lowji194/Bot-telegram-Tracuuphatnguoi).

[Tiếng Việt](README.md) · [MIT License](LICENSE)

## Distribution

This repository contains compiled binaries, runtime files and configuration directories rather than a complete C# source project.

| Component | Purpose |
| --- | --- |
| Bot_Phatnguoi.exe | Windows application |
| Bot_Phatnguoi.dll | Compiled application assembly |
| Bot_Phatnguoi.runtimeconfig.json | Runtime configuration |
| config/ | Local application settings |
| data/ | Local application data |

## Evaluation

Use an isolated Windows test environment with the required .NET runtime. Review the binaries and configuration before execution. Supply only credentials for your own Telegram bot, keep them private, and never expose personal vehicle records.

.NET 6 is out of support; current compatibility and maintenance of the packaged binaries have not been independently verified.

## Limitations

The project depends on an external traffic data service and may be affected by changes, access restrictions or incomplete results. Consult official Vietnamese traffic authority services to verify findings. Respect access controls and verification requirements.

## Support

Include the Windows version, .NET runtime, application version if available, and sanitized error logs when opening an issue. The full C# source is not distributed in this repository.

## License

[MIT](LICENSE). Independent project, not an official government application.
