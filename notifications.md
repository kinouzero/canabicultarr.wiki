# Alerts, notifications and journal

| What do you want to know? | Where to look |
| --- | --- |
| Which plants need attention? | Open the bell or **Dashboard → Actions due**. |
| Did a sensor report a problem? | **Monitoring → Alerts** |
| Was an email or push notification sent? | **Monitoring → Journal → Delivery history** |
| What did someone record about the site? | **Monitoring → Journal** |

## Define an alert

1. Open **Monitoring → Alerts**. Add a rule and choose the channel you want to watch. No rules are added by default.
2. To catch unusual readings, choose **Measurement outside bounds**. Set a lower limit, an upper limit, or both. A reading exactly on a limit is allowed.
3. To catch a device that has stopped reporting, use a missing-report rule instead. Choose how long to wait.
4. Check severity, reading age, and whether the rule is enabled. Save it.

A new reading inside the limits can clear a threshold alert. Old or missing data cannot confirm recovery. Acknowledging an alert records that someone reviewed it. It leaves the device and reading unchanged.

## Enable delivery

1. Configure Email, Browser push or Webhook credentials in **Settings → Connections**.
2. Use the connection's test action after saving. Email and webhook tests send actual test messages; storage and discovery checks have different effects described in the UI.
3. Configure installation channels in **Settings → Notifications**. Channels start disabled.
4. Each user chooses email/browser preferences and notification language in **My account → Notifications**. Browser permission and a current subscription are needed for push.

Webhooks support generic, ntfy and Apprise formats. Internal destinations require an explicit approved host/network configuration; loopback, link-local and metadata addresses remain blocked. Keep tokens private. Provider errors shown in the UI deliberately omit secrets.

## Read delivery history

Open **Monitoring → Journal → Delivery history** to inspect attempts and outcomes. Users see their own deliveries; administrators can also inspect webhook deliveries. Check the distinction between queued, failed and delivered rather than relying only on whether a bell item exists.

![Operational journal and delivery-history tab](https://raw.githubusercontent.com/wiki/kinouzero/canabicultarr/images/journal.png)

## Use the notification bell

**Actions** counts plants that need attention and equipment tasks due today or earlier. Open a maintenance reminder to view its equipment. Postponing it to a future date removes it from the count. Marking alerts as read leaves reminders in place.

A plant counts once even when both watering and a stage change are due. Choose **Urgency** to show stages at least three full days overdue first, or **Location** to group plants by site, room, and zone. The app remembers your choice.

A watering reminder shows the latest usable substrate reading, when it was taken, and the threshold it fell below. Without a usable reading, the reminder shows the watering interval and its deadline. A stage reminder shows its own deadline and how many full days it is overdue.

- Select a plant name to open its record.
- If you can manage the plant, select a reminder to open the corresponding form. Review and confirm before anything is recorded.
- Select the clock to hide that plant’s reminders in your own inbox for one hour. If the plant record changes, the app checks its reminders again. This leaves the dashboard, other users, and the plant timeline unchanged.

**Alerts** shows monitoring events and counts unread ones. **Mark all as read** applies only to alerts. Change your delivery preferences in your account. Administrators manage connections and delivery policy.

### Check one plant at a time

1. Open the bell and choose **Actions**. Choose **Location** to visit plants in the same area together.
2. Select **Rounds**. Use the arrows to move between plants, including across pages. Moving on leaves reminders unchanged.
3. Select an action and confirm it in the usual form. If the plant still needs attention, its other reminders remain visible. Otherwise the list advances automatically. Canceling a form records nothing.
4. Choose **Snooze 1 h** to return to a plant later, or **Back to list** to leave rounds.

Rounds only display reminders and open record forms. They never start a pump or send equipment commands.

## Keep an operational journal

Use the journal's create action to record an observation or intervention with its date, category, severity and optional record context. Search and filter entries when investigating an incident. Authorized corrections retain prior revisions. Plant care actions also have their own plant timeline; do not use a free-text journal entry as a substitute for a stock-consuming watering or repotting action.
