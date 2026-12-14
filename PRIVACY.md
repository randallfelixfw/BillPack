# Privacy & Permission Transparency

Full official Privacy Policy: **[https://billpack.pages.dev/privacy](https://billpack.pages.dev/privacy)**

## Core Guarantees
1. **100% Local Processing**: All email scanning, attachment downloading, SHA-256 deduplication, CSV generation, and ZIP compression happen strictly inside your browser's local memory.
2. **Zero OAuth & Zero Cloud Upload**: BillPack never requests Google OAuth mailbox tokens and never uploads your emails, attachments, vendor names, or financial amounts to any external server.
3. **Zero Tracking & Zero Analytics**: No telemetry scripts, no advertising SDKs, and no `chrome.storage.sync` cloud syncing.

## Minimal Manifest V3 Permissions
- `sidePanel`: Renders the BillPack workspace alongside your active Gmail™ tab.
- `storage`: Stores your local preferences, monthly Free quota counter, and cached Pro license status in `chrome.storage.local` (never synced to cloud).
- `alarms`: Periodically revalidates an activated Pro license key in the background.
- `scripting`: Injects the Gmail™ adapter into already-open Gmail™ tabs on install/update so you do not have to refresh manually.
- Host permissions:
  - `https://mail.google.com/*` & `https://mail-attachment.googleusercontent.com/*`: Reads active Gmail™ search results and downloads your selected attachments locally.
  - `https://api.polar.sh/*`: Used **only** if you enter an optional Pro license key to activate or validate it via Polar.sh.
