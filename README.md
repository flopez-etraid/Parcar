# Parcar

## Main features

### Live Parking Map
All parking sensors are displayed on an interactive Mapbox map. Each marker is color-coded by its current state — free, occupied, blocked, missing — and pulses when active. Clicking a marker shows a quick-info popup with the sensor name, status, signal data, and a link to its detail page.

### Device Detail Page
Each sensor has a dedicated page split into two panels. The left panel shows the current parking state, the detected vehicle plate (or "free" if empty), last update time, LoRaWAN signal metrics (RSSI, SNR, spreading factor, gateway ID), and the raw distance sensor readings alongside their configured min/max thresholds. The right panel shows the weekly schedule as a visual calendar, with tabs for the day-by-day event timeline.

### Remote Device Actions
From the detail page, operators can reboot a sensor remotely, edit its distance detection thresholds, download a QR code (PNG or SVG), locate it on the main map, and — for admins — permanently delete it with a confirmation dialog.

### Schedule & Date Overrides
Each device follows a weekly parking usage schedule. Operators can create named overrides for specific dates (e.g., public holidays), which pre-fill from the base schedule and can be independently edited or removed.

### Notification History
Each device has a live notification feed showing severity-coded alerts (red/yellow/green), the notification type, the message, and the parking state transitions that triggered it.

### Administration Panel
Admins can manage pilot configurations (parking state definitions, colors, icons, max durations per state, timezone), and manage users — including creating accounts with email/password, assigning which pilot contexts they can access, and granting admin privileges.

## Other

[User Guide](./UserGuide.md)

[Technical Details](./TechnicalDetails.md)
