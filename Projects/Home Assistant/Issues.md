# Home Assistant – Startup Log Issue Tracker
**Source:** homeassistant_startup(1).log  
**Log date:** December 11, 2026

## 1. Home Assistant / Docker / Network

- [ ] Investigate duplicate Home Assistant instance detected on the network.
  - Detected at `10.0.0.160`.
  - Reports the same Home Assistant instance ID as this installation.
  - Determine whether this is an old instance, duplicate installation, or cloned configuration.
  - **NOTE**: Old HASS on Pi. Saved until we can port the Z-Wave network

- [ ] Investigate Wemo SSDP multicast errors.
  - `Address already in use` on `10.0.0.203`.
  - `No buffer space available` on several Docker bridge interfaces.
  - Wemo discovery responder thread crashes.
  - Review Docker networking, multicast interfaces, and network mode.
  - Steps to fix: [[Server Network Configuration Cleanup]]

- [ ] Review Bluetooth container permissions.
  - Missing `NET_ADMIN` and `NET_RAW` capabilities.
  - Automatic Bluetooth adapter recovery is unavailable.
  - Determine whether these capabilities should be added to the container.

- [ ] Investigate transient WebSocket connection error.
  - `ClientConnectionResetError: Cannot write to closing transport`.
  - Determine whether this is an isolated connection interruption or recurring issue.

## 2. Integrations – Broken / Failed Setup

- [ ] Fix or replace Govee LAN integration.
  - Integration fails during setup.
  - Uses removed Home Assistant API method:
    `async_forward_entry_setup`.
  - Deprecated integration constant also detected.
  - HACS reports the repository as removed due to inactivity.
  - **Solution** (On Hold): [[Govee2MQTT Active Bug]]

- [ ] Fix LG ThinQ authentication.
  - `smartthinq_sensors` cannot authenticate.
  - Log reports invalid credentials / ThinQ API authentication failure.
  - Check LG account credentials, app terms of service, and integration compatibility.

- [ ] Fix SharkIQ authentication.
  - Authentication returns HTTP 401.
  - Error: `Suspicious request requires verification`.
  - Determine whether account verification or integration compatibility is the issue.

- [ ] Reauthenticate Alexa Media Player.
  - Alexa cloud authentication / connection issue.
  - Review integration login and relink if necessary.

- [ ] Configure HEOS credentials.
  - HEOS integration reports that the system is not logged in.
  - Favorites and streaming services are unavailable.

- [ ] Remove or replace Raspberry Pi Power Supply Checker.
  - Integration setup fails.
  - Under-voltage monitoring is not supported on this device.
  - Determine whether this integration is relevant to the current server hardware.

- [ ] Fix Mobile App notification target.
  - `notify.mobile_app_iphone` cannot be called.
  - Check whether the phone is still registered and whether the notify service name changed.

- [ ] Investigate Google / Firebase push notification error.
  - Firebase messaging reports `Incorrect padding`.
  - FCM push client shuts down.
  - Check affected integration credentials/configuration and whether push notifications are impacted.

## 3. Automations and Scripts

- [ ] Repair `Movie Mode` automation.
  - Unknown Z-Wave device referenced in trigger.
  - Automation is disabled during setup.

- [ ] Repair `Commute updater` automation.
  - Invalid configuration option: `enabled: false`.
  - Automation fails validation and is disabled.

- [ ] Repair `Link Den Remote to Patio Plug 1` automation.
  - Invalid `enabled` option.
  - Unknown Z-Wave device references in trigger/action.

- [ ] Repair `Link Den Remote to Patio Plug 2` automation.
  - Invalid `enabled` option.
  - Unknown Z-Wave device references in trigger/action.

- [ ] Repair `Link Den Remote to Den Lights` automation.
  - Invalid `enabled` option.
  - Unknown Z-Wave device references in trigger/action.

- [ ] Repair `Load Movie Mode` script.
  - References unknown device ID.
  - Affects WLED light and preset selection actions.

- [ ] Repair `TV State Change` script.
  - References unknown device ID.
  - WLED preset selection action cannot be configured.

- [ ] Audit remaining automations and scripts for stale device IDs.
  - Several references point to devices Home Assistant no longer recognizes.
  - Likely related to removed, re-paired, or replaced devices.
  - Review all disabled automations and scripts, not just those named above.

## 4. Helpers / Entity Configuration

- [ ] Resolve duplicate helper ID: `dynamic_volume_setting`.
  - Duplicate unique ID detected.
  - Home Assistant ignores one `input_select` instance.

- [ ] Resolve duplicate helper ID: `home_theater_volume`.
  - Duplicate unique ID detected.
  - Home Assistant ignores one `input_number` instance.

- [ ] Remove obsolete System Monitor sensor platform configuration.
  - `systemmonitor` platform setup is no longer supported in the current configuration format.
  - Review and migrate the affected sensors.

- [ ] Remove deprecated `base_url` configuration.
  - Located near `configuration.yaml` line 34.
  - Remove the deprecated option.

- [ ] Remove deprecated Google Calendar `track` option.
  - Located in `google_calendars.yaml`.
  - Setting has already been imported into the UI.

## 5. Template Sensors / Template Errors

- [ ] Fix dryer remaining-time template.
  - Entity: `sensor.dryer_remaining_ms`.
  - `as_timestamp()` receives `unknown` from `sensor.dryer_remaining_time_2`.
  - Template fails when the source sensor is unavailable.
  - Add state validation / appropriate fallback handling.

- [ ] Fix Harry commute template.
  - Source: `sensor.harrys_commute`.
  - `int` conversion fails when the sensor state is `unavailable`.
  - ETA and commute display template errors.

- [ ] Fix Morgan commute template.
  - Source: `sensor.morgan_commute`.
  - `int` conversion fails when the sensor state is `unavailable`.
  - ETA and commute display template errors.

- [ ] Audit other templates for assumptions about sensor availability.
  - Check uses of `int`, `float`, `as_timestamp`, and attribute lookups.
  - Handle `unknown` and `unavailable` states explicitly.

## 6. Frontend / Lovelace / Custom Cards

- [ ] Investigate duplicate Frigate card registration.
  - Browser error: `frigate-card` has already been defined.
  - Originates from Advanced Camera Card resources.
  - Check Lovelace resources for duplicate registrations or conflicting card versions.
  - Error repeats during frontend loading.

- [ ] Review installed custom cards reported as removed or archived by HACS Marketplace.
  - `custom-cards/bar-card` – repository removed / no longer maintained.
  - `custom-cards/spotify-card` – repository removed / no longer maintained.
  - `iantrich/roku-card` – repository archived.
  - `grinstantin/todoist-card` – repository archived.
  - `wez/govee-lan-hass` – repository removed due to inactivity.
  - Determine whether to replace, update, or remove each.

## 7. Device Tracking

- [ ] Investigate nmap_tracker warnings for `10.0.0.203`.
  - No MAC address found.
  - Warning repeats during scanning.

- [ ] Investigate nmap_tracker warnings for `10.0.0.237`.
  - No MAC address found.
  - Warning repeats during scanning.

- [ ] Verify whether both IP addresses still belong to active devices.
  - Check DHCP leases, network reachability, and device tracking configuration.

## 8. Custom Integration / Compatibility Warnings

- [ ] Review Spotcast custom integration.
  - Home Assistant warns it has not been tested by HA.
  - HACS Marketplace reports its repository as removed.
  - Verify whether it is still maintained and functioning.

- [ ] Review SmartThinQ custom integration compatibility.
  - Uses deprecated `CONN_CLASS_CLOUD_POLL` constant.
  - Scheduled for removal in HA Core 2027.5.0.

- [ ] Review Govee LAN custom integration compatibility.
  - Uses deprecated `CONN_CLASS_LOCAL_POLL` constant.
  - Scheduled for removal in HA Core 2027.5.0.
  - Also fails setup; see integration issue above.

- [ ] Review all custom integrations for current HA compatibility.
  - Identify abandoned repositories.
  - Check for unsupported APIs and deprecated constants.
  - Prioritize integrations that currently fail setup.

## 9. General Cleanup / Follow-up

- [ ] Review all disabled automations and scripts in Home Assistant.
- [ ] Review unavailable entities and remove stale references.
- [ ] Review HACS installed integrations and frontend resources.
- [ ] Verify all notification services are valid.
- [ ] Verify all integrations are still needed.
- [ ] Review Docker networking and container permissions.
- [ ] Take a full configuration backup before making changes.