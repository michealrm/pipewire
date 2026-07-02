# Summary — `bluez5.force-voice-recognition`

Adds a `bluez5.force-voice-recognition` boolean device property to PipeWire's
native HFP Audio Gateway backend. When true, the AG unconditionally advertises
HFP Voice Recognition (BRSF bit 2, value 4) in its `+BRSF` reply, so
spec-compliant headsets (e.g. Samsung Galaxy Buds 4) keep their voice-assistant
button bound to `AT+BVRA` instead of silently reassigning it. Default (property
absent/false) preserves existing behaviour exactly.

## Changes (all inside `spa/plugins/bluez5/`)

### `defs.h`
- `struct spa_bt_device`: added `bool force_voice_recognition;`.

### `bluez5-device.c`
- Device init (`if (info)` block): read the property into the device
  (lines 3383-3384), mirroring the existing `bluez5.disable-dummy-call` pattern:
  ```c
  if ((str = spa_dict_lookup(info, "bluez5.force-voice-recognition")) != NULL)
      this->bt_dev->force_voice_recognition = spa_atob(str);
  ```

### `backend-native.c`
- `+BRSF` construction (`rfcomm_hfp_ag`, lines ~1201-1209): when the device has
  `force_voice_recognition` set (and it is not already the hardcoded "Nano Pen"
  AG-initiated-VR case), OR the VR bit in:
  ```c
  } else if (rfcomm->device != NULL && rfcomm->device->force_voice_recognition) {
      ag_features |= SPA_BT_HFP_AG_FEATURE_VOICE_RECOG;   /* bit 2 = value 4 */
  }
  ```
  This adds **only** the VR bit — no unsolicited `+BVRA` and no VR SCO session
  (that HF-initiated flow is driven by the headset). The pre-existing telephony
  and "Nano Pen" code paths are untouched.
- New incoming `AT+BVRA=` handler in the `rfcomm_hfp_ag` command chain: logs at
  `spa_log_info` and replies `OK`:
  - `AT+BVRA=1` → `"BVRA: voice recognition activated by headset"`
  - otherwise → `"BVRA: voice recognition deactivated by headset"`
  This is what verification watches for to confirm the button press reached the AG.

## BRSF value before/after
- Base AG features on this build: `CODEC_NEGOTIATION(512) | HF_INDICATORS(1024) |
  ESCO_S4(2048)` plus `mm_supported_features()` = `REJECT_CALL(32) |
  ENHANCED_CALL_STATUS(64)`.
- The captured field from the bug report was `+BRSF: 3584` (0xE00) with VR bit
  clear. Setting `bluez5.force-voice-recognition = true` ORs in
  `VOICE_RECOG(4)`, so the VR bit (bit 2) becomes set. Depending on whether
  ModemManager features are compiled in, the value is `3584|4 = 3588` (0xE04)
  or `3680|4 = 3684`; either way **bit 2 is set**, which is what the headset
  checks. Sanity: `python3 -c "print(3584 | 4)"` → `3588`.

## btmon output snippet (AT+BVRA=1)
Not captured in this automated run. No Bluetooth audio device was connected
(`bluetoothctl devices Connected` was empty) and pressing the Galaxy Buds voice
button is a manual physical action, so live RFCOMM capture was not possible
non-interactively. See BLOCKERS.md #1. Manual test steps below.

## WirePlumber config
Path: `~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-force-vr.conf`
```
monitor.bluez.rules = [
  {
    matches = [
      {
        device.name = "~bluez_card.*"
      }
    ]
    actions = {
      update-props = {
        bluez5.force-voice-recognition = true
      }
    }
  }
]
```
Format matches the installed `/usr/share/wireplumber/wireplumber.conf.d/alsa-vm.conf`
(SPA-JSON `matches`/`actions`/`update-props`), the same mechanism `bluez5.hw-volume`
and `bluez5.disable-dummy-call` use.

## Build & deployment (non-destructive, no root, no /usr changes)
- Built with a Nix gcc that ignores `/usr/include`; required `CPATH=/usr/include`
  to find `bluetooth/bluetooth.h` (bluez-libs). Full command:
  ```
  meson setup build --buildtype=debugoptimized -Dspa-plugins=enabled \
    -Dbluez5=enabled -Dpipewire-alsa=disabled -Dpipewire-jack=disabled \
    -Dtests=disabled -Dexamples=disabled
  CPATH=/usr/include ninja -C build spa/plugins/bluez5/libspa-bluez5.so
  ```
- Built artifact: `build/spa/plugins/bluez5/libspa-bluez5.so`.
- Deployed to `~/.local/lib/spa-0.2/bluez5/libspa-bluez5.so` and told WirePlumber
  (the process that actually loads the bluez5 SPA plugin) to prefer it via a
  systemd user drop-in
  `~/.config/systemd/user/wireplumber.service.d/override-spa-plugin-dir.conf`:
  ```
  [Service]
  Environment=SPA_PLUGIN_DIR=%h/.local/lib/spa-0.2:/usr/lib/spa-0.2
  Environment=SPA_DATA_DIR=/usr/share/spa-0.2
  ```
  `SPA_PLUGIN_DIR` is colon-separated and tried in order, so only bluez5 is
  overridden; all other SPA plugins still load from `/usr/lib`. `SPA_DATA_DIR`
  keeps `bluez-hardware.conf` (quirks) loading from the system data dir since the
  local build's compiled-in datadir is `/usr/local/share`.
- Verified: after `systemctl --user restart wireplumber`, the service is active
  and its `/proc/<pid>/maps` shows
  `/home/chips/.local/lib/spa-0.2/bluez5/libspa-bluez5.so` loaded, with no quirks
  or config-parse errors in the journal.

## Manual test steps (require the physical Buds)
```bash
# Terminal 1 — capture
sudo btmon 2>&1 | tee /tmp/bvra-test.log

# Terminal 2 — watch PipeWire/WirePlumber logs for the BVRA info lines
journalctl --user -u wireplumber -f | grep -i BVRA

# Connect the Galaxy Buds 4, then press the voice-assistant button.
# Expect in btmon:
#   +BRSF: 3588   (or 3684) — VR bit (bit 2) set, was 3584
#   AT+BVRA=1     — emitted when the voice button is pressed
# Expect in the WirePlumber log:
#   BVRA: voice recognition activated by headset
```

## Restore to original state
```bash
rm ~/.config/systemd/user/wireplumber.service.d/override-spa-plugin-dir.conf
rmdir ~/.config/systemd/user/wireplumber.service.d 2>/dev/null
rm ~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-force-vr.conf
rm -rf ~/.local/lib/spa-0.2/bluez5
systemctl --user daemon-reload
systemctl --user restart wireplumber
```
No `/usr` files or system packages were modified; nothing to revert there.
The source tree changes remain in the git working tree (uncommitted).

## Scope note
The D-Bus / WirePlumber-signal stretch goal has been dropped — that is not
WirePlumber's responsibility. No Lua script was written. Remaining scope is
exactly: (1) PipeWire VR-bit patch, (2) WirePlumber config rule, (3) btmon
verification. Only the live btmon capture (needs the physical Buds + a manual
button press) is outstanding — see BLOCKERS.md.
