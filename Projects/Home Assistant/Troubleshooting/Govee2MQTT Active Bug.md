## Troubleshooting Paused (2026-12-11)

**Status:** Govee lights currently cannot be controlled through Home Assistant. Physical wall switches still work.

**Cause:** Upstream Govee2MQTT compatibility bug involving virtual Govee groups (`GeneralGroup`). A failed scene lookup causes Govee2MQTT to abort Home Assistant device registration.

**Current setup:**
- Govee2MQTT updated to `2026.04.12-6f5a8449`.
- All four physical H601C lights are discovered.
- MQTT connection to `10.0.0.237:1883` succeeds.
- Registration still fails because Govee's API returns `400 devices not exist` for a virtual group.

**Upstream tracking:**
- [Issue #760](https://github.com/wez/govee2mqtt/issues/760) – First report, December 8.
- [PR #764](https://github.com/wez/govee2mqtt/pull/764) – Handles malformed/null API responses.
- [PR #768](https://github.com/wez/govee2mqtt/pull/768) – Handles failed DIY-scene lookups for `GeneralGroup` devices.

Both PRs were still open as of December 11, 2026.

**Next steps:**
- Recheck upstream issues and PRs around December 18.
- Check for an official Docker image containing the fixes.
- Update Govee2MQTT and verify HA control.
- Do not delete Govee groups or remove existing HA integrations in the meantime.
- Once Govee2MQTT works, revisit cleanup of the old `govee_lan` integration.