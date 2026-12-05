## [1.1.9] - 2026-12-05

### Added
- Added automatic 1 MB log rotation (`RotateLogIfNeeded()`) in `WriteDiagnosticLog()` so `%LocalAppData%\420-clan-rpc\app.log` rotates to `app.log.old` when reaching `MaxLogBytes`.
- Added progressive Discord RPC reconnect backoff (`15s` -> `30s` -> `60s` -> `120s`) when disconnected, resetting immediately on `OnReady` or manual **Refresh Presence**.
- Added **Copy Status Summary** (`BuildStatusSummary()` and `CopyStatusSummaryToClipboard()`) in the tray menu to copy current runtime, update, rate-limit, and file-path diagnostics to the clipboard.
