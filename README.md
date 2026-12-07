# ClockClock for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/ArgonQQ/ClockClock
- Image: `argonqq/clockclock:0.8.0`
- Container port: 3000
- Required runtime variables: `SESSION_SECRET` and `ADMIN_PASSWORD` (generate locally; never commit them)
- Persistent data: `/app/data` in the `clockclock-data` volume
- The package does not ship the upstream example password; set a new administrator password before first start
- Real NAS evidence: `publish/extra100-clockclock-runtime-retry-20261203.json`
- Submission status: offline_only_not_submitted
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `clockclock-extra-tnas`, `clockclock-extra-tnas-arm64`
- Package version: `1.0.0`
