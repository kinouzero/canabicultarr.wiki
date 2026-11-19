# Alerts notifications and journal

Alerts detect conditions in stored measurements. Notifications deliver those alerts. The journal records operational entries and notification delivery history. These functions remain separate so a delivery failure does not erase an alert.

## Define an alert

Open **Monitoring → Alerts** and create a rule for an existing channel. Choose a threshold rule with one or both bounds, or a missing-report rule with a delay. Set severity, enablement and the permitted reading age. No automatic thresholds are prescribed.

A threshold opens when a fresh reading is outside the configured inclusive range. Old or absent data does not prove recovery; use a missing-report rule for silence. Acknowledge an episode after reviewing it. Acknowledgment records attention and does not change the measurement or command hardware.

## Enable delivery

1. Configure Email, Browser push or Webhook credentials in **Settings → Connections**.
2. Use the connection's test action after saving. Email and webhook tests send actual test messages; storage and discovery checks have different effects described in the UI.
3. Configure installation channels in **Settings → Notifications**. Channels start disabled.
4. Each user chooses email/browser preferences and notification language in **My account → Notifications**. Browser permission and a current subscription are needed for push.

Webhooks support generic, ntfy and Apprise formats. Internal destinations require an explicit approved host/network configuration; loopback, link-local and metadata addresses remain blocked. Keep tokens private. Provider errors shown in the UI deliberately omit secrets.

## Read delivery history

Open **Monitoring → Journal → Delivery history** to inspect attempts and outcomes. Users see their own deliveries; administrators can also inspect webhook deliveries. Check the distinction between queued, failed and delivered rather than relying only on whether a bell item exists.

![Operational journal and delivery-history tab](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/journal.png)

The bell in the user area opens in-app notifications. Personal delivery preferences belong to the account; connection credentials and installation-wide policy remain administrator settings.

## Keep an operational journal

Use the journal's create action to record an observation or intervention with its date, category, severity and optional record context. Search and filter entries when investigating an incident. Authorized corrections retain prior revisions. Plant care actions also have their own plant timeline; do not use a free-text journal entry as a substitute for a stock-consuming watering or repotting action.
