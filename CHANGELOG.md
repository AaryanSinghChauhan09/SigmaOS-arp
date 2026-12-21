# Changelog

## Unreleased

### Added

- initial arp component (2026-12-06, `f84fa8e`)

### Fixed

- Fix 'dev' filter: stop shifting away the keyword (2026-12-07, `ba372f4`)

### Changed

- tools-sigmaos.sh: replace stub with working interconnect tool (2026-12-08, `370f27c`)
- sigmaos-arp: map ipv4/ipv6 to -4/-6 family flags (2026-12-07, `a04ada3`)
- sigmaos-arp: fix family flag position (ip -4 neigh, not neigh -4); json output (2026-12-07, `6705e22`)
- sigmaos-arp: add json output; fix set -u crash on bare 'dev' arg (2026-12-07, `c73eb91`)
