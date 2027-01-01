# IntelliFlow – Email Assistant

An automated Outlook email triage workflow built using **Microsoft Power Automate** that instantly categorizes incoming emails based on priority and content.

## How It Works
- **Trigger:** `When a new email arrives (V3)` monitors the Outlook inbox in real time (no manual refresh or polling required).
- **Logic:** Uses a `Compose` action and a `Switch` statement to evaluate incoming email content and classify it automatically.
- **Categories Assigned:**
  - `urgent` – High-priority messages needing immediate attention
  - `action required` – Emails requiring a task or reply
  - `fyi` – Informational updates
  - `low priority` – Routine or non-urgent messages

## Files Included
- `IntelliFlow-Email-Assistant-Flow.zip.zip` – Exported Microsoft Power Automate flow package.

## How to Import
1. Go to [make.powerautomate.com](https://make.powerautomate.com).
2. Click **My flows** → **Import** → **Import Package (Legacy)**.
3. Upload the `.zip` file from this repository and connect your Outlook account.
