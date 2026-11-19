# Canabicultarr handbook

Canabicultarr connects individual plant records, locations, stock and environmental measurements. Use this handbook to install the application, carry out daily work and administer an instance. Screenshots show fictional records in an isolated demonstration instance. Available controls depend on your permissions and configuration.

## Choose a guide

| Your task | Guide |
| --- | --- |
| Install a new instance and create its administrator | [Installation](https://github.com/kinouzero/canabicultarr/wiki/installation) |
| Find records, use filters and work from a phone | [Navigation and dashboard](https://github.com/kinouzero/canabicultarr/wiki/application-navigation) |
| Create a strain, track a plant and record care | [Plants and strains](https://github.com/kinouzero/canabicultarr/wiki/plants) |
| Configure stages, branches, durations and planned actions | [Lifecycle](https://github.com/kinouzero/canabicultarr/wiki/lifecycle) |
| Organize sites, rooms and zones | [Locations](https://github.com/kinouzero/canabicultarr/wiki/locations) |
| Declare hardware and inspect its readings | [Hardware and measurements](https://github.com/kinouzero/canabicultarr/wiki/measurements) |
| Connect Home Assistant, Homebridge, MQTT, HTTP or standard BLE sensors | [Integrations](https://github.com/kinouzero/canabicultarr/wiki/integrations) |
| Receive alerts and inspect notification deliveries | [Alerts and journal](https://github.com/kinouzero/canabicultarr/wiki/notifications) |
| Manage supplies, pots and storage locations | [Inventory](https://github.com/kinouzero/canabicultarr/wiki/inventory) |
| Upload, preview and organize files and photos | [Files and photos](https://github.com/kinouzero/canabicultarr/wiki/documents) |
| Manage your account, users and access profiles | [Accounts and access](https://github.com/kinouzero/canabicultarr/wiki/accounts) |
| Configure appearance, catalogs, connections and retention | [Settings](https://github.com/kinouzero/canabicultarr/wiki/settings) |
| Back up, update or troubleshoot an installation | [Operations](https://github.com/kinouzero/canabicultarr/wiki/deployment) |
| Develop, build and run focused checks | [Development](https://github.com/kinouzero/canabicultarr/wiki/local-development) |
| Understand the data and module boundaries | [Architecture](https://github.com/kinouzero/canabicultarr/wiki/architecture) |
| Integrate with the application API | [API reference](https://github.com/kinouzero/canabicultarr/wiki/api), [OpenAPI](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/openapi.yaml) |

## Your first workflow

After installation, create a site and its rooms/zones, add a strain, then create a plant from that strain. Hardware and integrations are optional: manual plant tracking works without them. Add stock items if you want care actions to record consumption. Configure alert rules and delivery channels separately; importing a sensor does not enable notifications or device automation.

![Dashboard with site selection, counters and grouped plant cards](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/dashboard.png)

The dashboard is the daily entry point. The guides explain individual workflows in more detail.

## Release scope

The application is deployed with Docker and supports server-connected use from desktop and mobile browsers. The PWA provides a limited offline fallback; full offline editing, bidirectional synchronization and standalone Desktop installers are not included. Physical Bluetooth and mobile-device behavior depend on the host, browser and hardware and require verification on your installation.
