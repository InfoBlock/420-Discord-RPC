## [1.1.9] - 2026-12-05

### Added
- Added automatic 1 MB log rotation (`RotateLogIfNeeded()`) in `WriteDiagnosticLog()` so `%LocalAppData%\420-clan-rpc\app.log` rotates to `app.log.old` when reaching `MaxLogBytes`.
- Added progressive Discord RPC reconnect backoff (`15s` -> `30s` -> `60s` -> `120s`) when disconnected, resetting immediately on `OnReady` or manual **Refresh Presence**.
- Added **Copy Status Summary** (`BuildStatusSummary()` and `CopyStatusSummaryToClipboard()`) in the tray menu to copy current runtime, update, rate-limit, and file-path diagnostics to the clipboard.

[unreleased]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.9...HEAD
[1.1.9]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/InfoBlock/420-discord-rpc/compare/v1.1.1..v1.1.2
[1.1.1]: https://github.com/InfoBlock/420-discord-rpc/releases/tag/v1.1.1
[1.1.0]: https://github.com/InfoBlock/420-discord-rpc/releases/tag/v1.1.0
[1.0.0]: https://github.com/InfoBlock/420-discord-rpc/releases/tag/v1.0.0
