# Ron Burgundy

Ron's code for the Raspberry Pi and the Android tablet that plays Whiteout Survival. It talks to
Discord through HotBot (Railsification/mistakeonwheels); HotBot's Discord side of Ron stays there.

- `tools/ron_burgundy/` — Ron himself. The Pi checks this repo's releases every 3 hours and installs
  a newer `ron-pi-vX.Y.Z`. To ship a change, change the code and raise the tag in
  `tools/ron_burgundy/RELEASE`; the release workflow builds and publishes it.
- `tools/ron_map/` — the map scanner (`!ron map`). It runs as its own service on the Pi and picks up a
  newer `ron_map_scan.py` from this repo's `main` branch by itself when it is idle.
- `tests/` — tests for both. The release workflow runs them before publishing.

Moved here from mistakeonwheels on 31 Dec 2026, with its history.
