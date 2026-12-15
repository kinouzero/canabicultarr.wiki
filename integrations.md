# Connect external sources

You can track plants without connecting any devices. If you have a device, start with the place where you already see its readings.

| What you have | Where to start |
| --- | --- |
| A device listed in Home Assistant | [Import the device and its channels](#home-assistant) |
| An accessory in Homebridge | [Check the accessory list and import it](#homebridge) |
| A nearby Bluetooth sensor | [Check Bluetooth compatibility on the host computer](#bluetooth-low-energy-ble) |
| A device that sends readings to an MQTT broker | [Connect its topic](#mqtt) |
| A device or script that sends data to a web address | [Set up HTTP](#http) |

For a connected service, enter its sign-in details in **Administration → Settings → Connections**. Wait for the settings to save and test the connection. In **Integrations**, choose what to import. Then look for the first reading under **Monitoring → Measurements**. A successful sign-in alone only tells you the app can reach the service.

If a field is locked, the person running the server set it in the configuration file. [Check a problem](#diagnose-a-source) · [Control equipment](#control-linked-equipment)

Use **Search channels** and **Channel status** above an integration’s list to find connected channels by name, device, measurement type or provider reference where available. The filters apply to both views and all result pages. Bluetooth shows paired devices with at least one matching channel.

## Home Assistant

1. Configure the instance URL and a long-lived access token in Connections → Home Assistant.
2. Enter the editable values, wait for the automatic save, then test the connection.
3. Open **Integrations → Home Assistant**, browse devices and select the ones to import.
4. Leave the channels you need turned on and select **Import devices**.
5. Enable collection and inspect a first reading in Measurements.

![Home Assistant integration and collection status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/integration.png)

Configure the synchronization interval to match the source's reporting behavior. Optional event updates complement reconciliation. A connection can succeed while a particular entity has no valid numeric state; inspect its state and unit rather than assuming every imported entity produces measurements.

The device picker shows up to five channel names before you select a device. Select a device to see every compatible channel. New channels start selected. Turn off any you want to skip. Already linked channels stay in place. You can select up to ten devices across pages and import up to 1,000 channels at once.

Partially imported devices can be imported again to add missing channels. Existing names, disabled states, history and manual hardware are preserved. In **Monitoring → Hardware → Measurement channels**, edit a channel to rename it or disable it in the Measurement tab. Home Assistant on/off states are collected as binary values. Homebridge textual identity/configuration characteristics are metadata rather than numeric measurement channels.

### Missing devices and readings

**Integrations → Home Assistant** and **Monitoring → Hardware** check the physical devices on the current page against the configured Home Assistant registry. This check is available to integration managers with unrestricted location access. Use Refresh to check again.

- **Unavailable in Home Assistant** means the device is still registered but no entity currently reports a usable state. Check its connection. A failed registry query also leaves all devices intact.
- **Missing from Home Assistant** means the registry no longer contains the device ID or any entities for it. Standalone entities without a physical device ID are excluded from this check.
- Choose **Remove device** and review the total number of entities and affected plants. Canabicultarr rechecks the registry and local configuration before disconnecting all the device's channels, including paused channels and those outside the current page. It clears active assignments and controls and retires the hardware. Previous measurements and historical assignments remain available. No deletion is sent to Home Assistant. Shared sources and insufficient permissions prevent group removal.

Removing an individual Home Assistant link hides its unconnected channel from location tiles until reimport or assignment of another source. After a hardware assignment, an unchanged REST state may predate the new placement. If the current assignment has no usable reading, polling checks the actual Home Assistant report time and may request a state refresh with `homeassistant.update_entity`. Retries are limited to once every five minutes per link version and placement. Only a genuine report since the assignment can supply the new placement. Older observations keep their original timestamps and locations.

## Homebridge

1. Open **Accessories** in Homebridge itself. If it’s empty, check Accessory Control there first. Canabicultarr cannot import accessories that Homebridge doesn’t expose.
2. In **Settings → Connections → Homebridge**, enter the Homebridge UI address, username, and password. The app renews the session automatically.
3. Test the connection. Open **Integrations → Homebridge**, select an accessory, and turn off any channels you want to skip before importing. Multiple services on one accessory stay together.
4. Check for readings in **Monitoring → Measurements**. For Tuya equipment, use its Homebridge accessory. There is no direct Tuya Cloud connector.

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

Open **Integrations → Diagnostics**. This page shows the last recorded results without sending device commands.

1. The default **Issues first** sort puts sources that need attention at the top of the list across all pages. Turn on **Sources to check** to see only missing or old readings, disabled channels, and failed connections. The counter covers all your accessible sources, regardless of the list filters.
2. Read the suggested next step on the source card and check when the last reading was received. Expand **Collection details** for additional timestamps. The incident button opens the latest usable reading and related alerts.
3. Choose **Open integration** to search the integration for the sensor name. Check the device name if more than one channel matches. After making a correction, check for a newer reading.

To find channels that have gone quiet, choose **Reading age → Active channels without recent readings**. This filter includes enabled sources with missing or stale readings. Paused sources and recent readings with unrelated errors stay out of the list.

Open **Breakdown by integration and status** below the list to see counts by provider, configuration and reading age.

![Source diagnostics with collection and channel status](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/diagnostics.png)

## Control linked equipment

**These controls operate real equipment.** A chart opens history. On a switch tile, you can read the name and status without sending a command. Use **Turn on** or **Turn off** to request a specific state. On a pump tile, **Control** opens a dialog where you can choose an action. To inspect a device without operating it, open its hardware record.

### Lights, sockets, and fans

1. Open **Monitoring → Hardware** and choose the device.
2. Choose a compatible control. Imported hardware uses its existing integration and only offers commands for that device. A manually added item needs a compatible linked control.
3. Choose manual control or fixed on/off times. You can still turn the device off manually in automatic mode. The next scheduled action remains in place.
4. Open **Monitoring → Hardware → Schedules** to check the time zone, next command, and last automatic result.

### Pumps

If Home Assistant lists your pump as a water valve, import it from **Integrations → Home Assistant**. Import again to add a valve channel that was previously missing. When the device has one controllable valve, Canabicultarr links it in **Auto** mode. Import never starts a pump. If the device has several valves, use **Monitoring → Hardware → Configure pump** to choose the right output. Changing or removing a control is respected on subsequent imports.

If Home Assistant exposes the pump as a switch, import the device and change its category to **Pump** in **Monitoring → Hardware**. When the device has a single available switch and its channel is enabled, Canabicultarr selects it in **Auto** mode. This saves the link without running the pump. If the pump does not stop itself, choose **Timer** or **Manual** before starting it. For multiple outputs, select the correct one yourself.

Already attached a pump but cannot see its button? Run a collection in **Integrations → Home Assistant**. If the previous version could not read the valve, the first successful poll can restore its control without removing the plant assignment. Check **Monitoring → Hardware → Configure pump** if the control is still missing.

Use the pump button on the integration card, in Hardware, or on its status tile. Choose **Stop** to close the valve even if it was opened outside Canabicultarr. **Start** works without a plant. To record a watering, select a linked plant before starting, then confirm the watering separately. Operating the device alone creates no watering record.

Only valves that support both opening and closing are offered. Gas valves are excluded. Open and closed readings appear as on and off.

Choose how the pump stops before starting it. A self-stopping pump manages its own cycle. A timer stops the pump after the selected interval. In manual mode use **Stop**. A self-stopping pump also offers **Stop** if the connected service supports it. A press-only button cannot issue a stop command.

If the pump is linked to one eligible plant, the app selects it for you. If there are no direct plant links, choose a plant in the assigned space. Recording watering is optional. Closing the form does not stop the pump. If you record watering, check what was actually used before saving. Timer and manual pumps must stop before another start.

### Check the result

For explicit on/off commands, the app checks the reported state first. If it already matches, nothing is sent. Otherwise the app sends one command and checks the reported result. A self-stopping pump may run only briefly.

Open **Monitoring → Hardware**, choose a device, then expand **Command history**. Each row shows when a request ran, what triggered it, the requested state, and what the integration actually reported. Opening the history does not send a command.

- **Confirmed** includes cases where the device was already in the requested state.
- **Sent** means a self-stopping pump received a start request through its integration. The app cannot verify the final state.
- **Unconfirmed** means the integration reported a different state or did not return a reliable result.

History follows your location permissions, including where the device was assigned at the time. Older records without assignment information are visible only to users with access to all locations. An unknown state means no final reading was saved.

Visible tiles refresh automatically. If the state is uncertain, check the physical device before trying again. A failed refresh can leave the old value visible with a warning. Read-only channels cannot switch devices.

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

## Check when a source went offline

In **Integrations → Diagnostics**, use the clock on the source card to open **Interruptions and recoveries**. The list shows the start, the recovery time or **Ongoing**, and the number of recorded failures. Repeated failures stay together until recovery. The list uses categories so private provider responses stay out of the history.

The scheduler checks for silent channels and unavailable credentials every five minutes. Opening the history reads existing records without sending a command to a device.
