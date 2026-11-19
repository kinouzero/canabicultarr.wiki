# Connect external sources

Connection credentials belong in **Administration → Settings → Connections** or `.env`. The Integrations workspace manages source entities, imports and collection. Start by testing the saved connection, then import or bind only the records you need.

Use **Search channels** and **Channel status** above an integration’s list to find connected channels by name, device, measurement type or provider reference where available. The filters apply to both views and all result pages. Bluetooth shows paired devices with at least one matching channel.

## Home Assistant

1. Configure the instance URL and a long-lived access token in Connections → Home Assistant.
2. Enter the editable values, wait for the automatic save, then test the connection.
3. Open **Integrations → Home Assistant**, browse devices and select the ones to import.
4. Import each selected device with all its compatible numeric and boolean channels.
5. Enable collection and inspect a first reading in Measurements.

![Home Assistant integration and collection status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/integration.png)

Configure the synchronization interval to match the source's reporting behavior. Optional event updates complement reconciliation. A connection can succeed while a particular entity has no valid numeric state; inspect its state and unit rather than assuming every imported entity produces measurements.

The device picker groups channels by the provider’s physical device identity. It shows the device category, model, total channel count and a preview of up to five channels. Searching for one channel still imports its complete device. Choose up to ten devices across pages; the server expands their full channel lists, up to 1000 channels per import. The footer keeps the selection count and Import button visible.

Partially imported devices can be imported again to add missing channels. Existing names, disabled states, history and manual hardware are preserved. In **Monitoring → Hardware → Measurement channels**, edit a channel to rename it or disable it in the Measurement tab. Home Assistant on/off states are collected as binary values. Homebridge textual identity/configuration characteristics are metadata rather than numeric measurement channels.

## Homebridge

Configure the Homebridge UI URL and username/password; the application obtains and refreshes its API token. Homebridge must expose accessories through its own Accessory Control configuration. If Homebridge UI's Accessories page is empty, fix that upstream before importing.

Load devices from **Integrations → Homebridge**, import complete accessories and collect their channels. Multiple services on the same accessory share one hardware record. Authentication success alone does not prove accessory discovery is working. Check both discovery and collection results. Tuya devices can be exposed through Homebridge; there is no direct Tuya Cloud connector.

## MQTT

Configure broker host, port, TLS and credentials in Connections → MQTT. Use verified TLS when available; a trusted private CA can be configured. Create manual hardware and a channel, then add an MQTT source for that channel and an **exact topic**. Arbitrary broker messages do not discover devices automatically.

Choose the supported payload mapping in the source editor and keep its unit consistent with the channel. The worker subscribes to selected topics; it does not publish device commands. A sensor has one ingestion source, and a topic identifies one mapping for the configured broker. Pause a source to stop accepting its samples. Clean-session reconnect windows can miss nonretained messages, so this feed is not a durable broker archive.

## HTTP

Create a manual channel, then create an HTTP source in the MQTT/HTTP integration area. Copy the issued bearer credential once into the sending device's secure configuration. The application stores its hash; rotate it if lost or exposed. Pause or revoke a source to stop ingestion.

Send JSON to the source-specific URL shown by the UI, with the matching unit and timezone-aware observation timestamp. Example placeholders:

```http
POST /api/v1/ingestion/http/{source-uuid}
Authorization: Bearer {private-source-token}
Content-Type: application/json
Accept: application/json

{"value":"22.4","unit":"°C","observed_at":"2026-11-16T12:00:00Z"}
```

Use the source's documented payload and exact channel unit. Browser session cookies do not authenticate this endpoint. See [API](https://github.com/kinouzero/canabicultarr/wiki/api) for response conventions.

## Diagnose a source

Open **Integrations → Diagnostics** to separate configuration, collection activity and reading age. This view reads recorded status without contacting providers. Follow the channel link to its history. A successful connection test validates a different boundary from a successful sample import.

![Source diagnostics with collection and channel status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/diagnostics.png)

## Control linked equipment

The hardware list and record details show the integrations linked to each device. Supported power bindings expose explicit controls on compatible hardware, including lights, sockets, and fans. Configure manual mode or fixed on/off times where available. For imported hardware, the device’s integration is selected automatically and the command picker lists compatible controls from that device. For manually added hardware, select a compatible control from the chosen integration. Pumps support self-managed stopping, a timer or manual stopping. Pump activation and watering recording are separate actions. After starting a pump, you can close its controls without recording watering and start it again later. Recording the last activation is optional; confirm the actual fertilizer choice and volume if you record it. Timer/manual pumps still require stopping before another start. Auto-mode pumps also expose a manual Stop for their latest activation when the provider supports an off command; press-only button entities cannot be stopped. Manual light, socket, and fan commands remain available in automatic schedule mode and do not change its configured schedule.

The server reads the state reported by the integration before sending an on/off command. When the requested state already matches, it sends no write. Otherwise it sends one write and confirms success only after the integration reports the requested state. Manual and timer pump starts and supported stops use the same verification. Starting a self-stopping pump requests a cycle, whose running state can be momentary. These actions operate real equipment. Read-only imports and diagnostics do not issue commands. Do not repeat an uncertain activation without checking the device's actual state. Schedule and control availability depend on the provider binding, enabled configuration and permissions; a manual inventory/hardware entry alone cannot be switched remotely.

Imported writable on/off channels expose a clickable state tag on the Measurements page and a full clickable area on dashboard/plant tiles. A click requests the opposite of the displayed state; ordinary measurements keep their history, while binary state-only channels do not open statistics. Editing permission on the hardware is required. Provider write capability is refreshed during import/collection and checked again before each command. Read-only flags remain informational. Existing pump controls retain their configured stop mode and watering workflow; an unconfigured pump is not activated through a generic switch.

After a pump, light, socket, fan, or writable-channel command, mounted dashboard/plant tiles for that device refresh from the provider automatically. Only displayed channels are requested, in bounded batches; Homebridge characteristics share service reads. Two short follow-up reads handle delayed provider updates. Read failures keep the previous values and mark them stale; history continues to come from normal collection. No command is repeated as part of refreshing.

## Bluetooth Low Energy (BLE)

Docker owns Bluetooth operations through either the Linux host's **BlueZ system D-Bus** or an **authenticated native relay** on macOS/Windows/Linux. The radio and sensors must be near that host. The frontend only sends discovery/read requests and polls their results; Safari, Firefox, Chrome and mobile browsers can all use this interface without browser Bluetooth permission.

### Host and Docker setup

Use a Linux Docker host with a working BLE adapter (integrated or USB), BlueZ 5.55+ and its system D-Bus socket. Install/enable BlueZ using the host distribution's normal administration tools. Verify the adapter on the host with `bluetoothctl show` and check `/run/dbus/system_bus_socket`. No host configuration is changed by the application.

```sh
# From the project root, on the Linux Docker host:
# Enable BLUETOOTH_ENABLED=true and BLUETOOTH_TRANSPORT=bluez in .env.
# Uncomment the Linux BlueZ socket bind mount documented in compose.yaml.
# Set BLUETOOTH_ADAPTER=hci1 only if hci0 is not the desired adapter.
docker compose up -d --build app
docker compose exec app php artisan migrate --force
```

The commented Linux configuration in `compose.yaml` enables Bluetooth and mounts the existing system bus socket. It does not create a missing host socket, add another service, require host networking or enable `privileged`. The normal image includes a small Python/Bleak helper; web requests and queued integration jobs continue to run as the existing application service user. D-Bus authorization is enforced by the host: grant that service UID the required BlueZ access if the distribution's policy does not already allow it. A read-only socket mount does not turn the D-Bus API into a read-only API. Do not run the whole application privileged to work around host policy.

`BLUETOOTH_ENABLED` defaults to `false` until explicitly enabled. `BLUETOOTH_ADAPTER` defaults to `hci0`. These are host deployment settings, not browser/device-specific preferences. Keep the existing queue worker enabled: operations use its `integrations` queue. Scan/read processes share an adapter lock and have bounded timeouts. See the [Bleak Linux guide](https://bleak.readthedocs.io/en/stable/backends/linux.html) for BlueZ and D-Bus user-namespace requirements.

### Native relay on macOS and Windows

The relay uses Bleak's native CoreBluetooth (macOS) or WinRT (Windows) backend. Linux can also use it. Docker still initiates all application operations; the browser never accesses the radio. Unlike direct Linux access, this mode needs a small Python process running on the host because Docker's Linux VM does not automatically expose its integrated radio.

From a checkout of this repository on the host, create a private virtual environment and install the helper requirements (Python 3.11+ with a version supported by Bleak):

```sh
# macOS / Linux
python3 -m venv .venv
.venv/bin/python -m pip install -r backend/scripts/bluetooth/requirements.txt
export CANABICULTARR_BLUETOOTH_TOKEN='<private-random-token-at-least-32-characters>'
# Trusted Docker-to-host network only; restrict the listener with the host firewall.
.venv/bin/python backend/scripts/bluetooth/relay.py --host 0.0.0.0 --allow-http
```

```powershell
# Windows PowerShell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/scripts/bluetooth/requirements.txt
$env:CANABICULTARR_BLUETOOTH_TOKEN = '<private-random-token-at-least-32-characters>'
.\.venv\Scripts\python.exe backend/scripts/bluetooth/relay.py --host 0.0.0.0 --allow-http
```

Generate a random token locally, for example with `python -c "import secrets; print(secrets.token_urlsafe(32))"`. Keep it in private host configuration, not source control or shell scripts committed to the repository. Leave the relay running or configure startup using the host's normal service manager. On macOS, start the relay from Apple Terminal for the initial permission prompt, and grant that terminal/Python process Bluetooth access in privacy settings; Windows needs a working Bluetooth driver and its Bluetooth service. A Python virtual environment is ignored by Git and Docker.

For TLS, replace `--allow-http` with `--cert /path/to/cert.pem --key /path/to/key.pem`. Non-loopback listeners require TLS unless HTTP is explicitly opted into. The default listener is loopback if `--host` is omitted. Permit only the application/Docker host network through the firewall; do not expose this relay publicly.

Configure private `.env` (same token as the relay):

```dotenv
BLUETOOTH_RELAY_URL=http://host.docker.internal:8766
BLUETOOTH_RELAY_TOKEN=<same-private-random-token>
# Explicit opt-in only for the trusted local Docker-to-host connection above:
BLUETOOTH_RELAY_ALLOW_HTTP=true
```

Docker Desktop provides `host.docker.internal`; Colima/Lima may use `host.lima.internal`. Both names resolve in the tested local Colima setup. Use the hostname/address reachable from **inside the container**. On another Linux host, a private host IP can be used. The application validates and pins private/loopback DNS addresses, blocks metadata/public destinations and redirects, and never exposes the token or radio address in API results.

For HTTPS, use the relay's certificate hostname in `BLUETOOTH_RELAY_URL`, keep `BLUETOOTH_RELAY_ALLOW_HTTP=false`, and either use a trusted certificate or mount its trusted CA file into the container and set `BLUETOOTH_RELAY_CA_FILE` to that container path. Use a host directory shared with Docker for CA bind mounts. TLS verification is never disabled.

```sh
# Set BLUETOOTH_ENABLED=true and BLUETOOTH_TRANSPORT=relay in .env.
docker compose up -d --build app
docker compose exec app php artisan migrate --force
```

Select `BLUETOOTH_TRANSPORT=bluez` or `relay` in `.env`. Without an explicit choice, `auto` uses the configured relay URL and otherwise selects direct BlueZ. Relay mode needs no D-Bus socket mount or additional Docker service. `BLUETOOTH_ADAPTER` selects a Linux `hciN` adapter; native macOS/Windows use the OS default adapter.

**Compatibility:** no hostname, Zero-specific hardware or adapter brand is hardcoded. Supported integrated/USB BLE radios use the host's working driver and Bleak's [OS backends](https://bleak.readthedocs.io/en/stable/backends/). This is not a guarantee for every radio/driver or proprietary sensor. Native macOS/Windows radio acceptance and a representative physical sensor still need verification; the Docker-to-native-relay network protocol has been tested with a simulated radio.

For macOS permission or `SIGABRT` issues in an IDE/third-party terminal, see the [Bleak troubleshooting guide](https://bleak.readthedocs.io/en/stable/troubleshooting.html). A packaged launcher must declare `NSBluetoothAlwaysUsageDescription`; this repository provides a terminal-launched helper, not a signed desktop installer.

### Discovery and readings

1. Open **Integrations → Bluetooth**, then **Discover sensors**. The server scans for standard Environmental Sensing (`0x181A`) or Battery (`0x180F`) advertisements and returns at most 100 candidates. No native browser chooser is used.
2. Click **Add**. The server connects, reads supported standard temperature (`0x2A6E`, signed hundredths of °C), air humidity (`0x2A6F`, hundredths of a percent) and battery (`0x2A19`, percent), then creates/reuses one hardware record and its channels. Discovery candidates expire after five minutes. Names and disabled channel states are preserved.
3. Use **Hardware and names** to rename channels or assign hardware to plants/locations. Disabled channels are not stored. Vendor-specific protocols, classic Bluetooth, encrypted advertisements, OS pairing/PIN workflows and GATT writes are not implemented.
4. Use a device's **Read** action for another server reading. The job continues if the page closes; returning to the page resumes its latest operation. Collection is manual; no periodic collector is claimed. A failed status poll can be resumed without repeating the radio command.
5. **Unpair** disables the application association while preserving hardware, measurements and historical assignments. It does not alter the host's OS pairing records.

Discovery, management and reading require `integrations.manage` and unrestricted location access, checked again in queued work and before persistence. Browser-provided readings/timestamps are rejected. Candidate IDs and operation results are scoped to the initiating user/session. Reusing an identical request UUID returns the existing operation; changing its input is rejected. Expired/revoked work cannot access the radio. Adapter operations are serialized, and samples retain transactional deduplication, versions and historical provenance.

Radio addresses are encrypted at rest and are never returned in list/discovery/status results or logged. Standard GATT provides no measurement-quality flag, so readings have unknown quality. Air humidity, substrate humidity and battery remain different measurement natures. A representative physical device and Linux host still require acceptance testing.

Use the view controls to switch between cards and a table. The header checkbox selects visible integration records for batch removal. MQTT and HTTP sources with stored measurements retain their history and can be paused or revoked instead.
