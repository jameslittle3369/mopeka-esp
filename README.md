# mopeka-esp

ESPHome config for an M5Stack **AtomS3 Lite** (C124) that listens for a
**Mopeka Pro** propane sensor's BLE advertisements and posts every value to
sensors-backend-fastapi. Decoding uses ESPHome's built-in
[`mopeka_pro_check`](https://esphome.io/components/sensor/mopeka_pro_check/).
No Home Assistant, the same pattern as `econet-esp`.

## Hardware

- AtomS3 Lite on a USB-C 5 V supply, within BLE range of the tank (about
  10 m or less, ideally with line of sight) and inside WiFi coverage.
- Mopeka Pro magnet-mounted on the bottom of a **vertical** 20/30/40 lb
  cylinder. Set `tank_type` in `propane.yaml` to match (`20LB_V`, `30LB_V`
  or `40LB_V`): it sets the empty/full distances behind the level %, and the
  Grafana dashboard's lb math.

## First flash and finding the MAC

```bash
uv tool install esphome
cp secrets.yaml.example secrets.yaml   # fill in WiFi; leave the placeholder MAC
esphome run propane.yaml               # USB-C, pick /dev/cu.usbmodem…
```

If no USB port appears, hold the AtomS3's side button ~2 s (download mode)
and retry.

The `mopeka_ble` block logs every Mopeka in range with its MAC. The device
can run off a USB power bank near the tank for this step. Press the
sensor's SYNC button if it doesn't show up. Then:

1. Put the MAC in `secrets.yaml` as `mopeka_mac`.
2. Delete the `mopeka_ble:` block from `propane.yaml`.
3. `esphome run propane.yaml` again (OTA from now on).

Status page: http://propane-tank.local. `esphome logs propane.yaml` streams
the logs.

## What gets posted

Every `post_interval` (60 s), after the first advertisement is heard, the
ESP POSTs to `${api_url}/propane-tanks/${name}/log`:

- `level_pct`, `distance_mm`, `temperature_c`, `battery_pct`,
  `signal_quality` (0 none .. 3 high), `ignored_reads`
- `rssi_dbm` (Mopeka BLE signal) and `wifi_rssi_dbm`
- `raw`: the newest manufacturer-data advertisement as hex, and `raw_age_s`.
  The backend decodes the fields ESPHome doesn't expose from it: battery
  volts, the SYNC button and the accelerometer X/Y.

The backend stores every post in `propane_tank_packets` and only changed
readings in `propane_tank_logs` (RSSI is ignored for that check). The JSON
keys must match `PropaneTankLogRequest` in
sensors-backend-fastapi/app/schemas/propane.py.

## Troubleshooting

- **Read quality 0 / no level:** the sensor isn't coupled to the tank
  bottom (it needs to sit flat and centered, steel to magnet), or the tank
  is nearly empty. That's mounting, not config.
- **`raw_age_s` climbing:** the Atom isn't hearing the sensor. Move it
  closer, or check the MAC.
- **Not Home Assistant:** `api: reboot_timeout: 0s` stops ESPHome's
  reboot-every-15-min when no API client connects.
