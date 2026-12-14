# BillPack — PDF Invoice & Receipt ZIP Downloader for Gmail™

[![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Install%20Free-059669?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/jbiighkhmgjdjplmklfbjepgigdeljgo)
[![Microsoft Edge Add-ons](https://img.shields.io/badge/Microsoft%20Edge-Install%20Free-0078D7?logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/cgapcnikmhgofpmnhamgehjphoeinnmp)
[![Website](https://img.shields.io/badge/Website-billpack.pages.dev-0f172a)](https://billpack.pages.dev/)
[![Version](https://img.shields.io/badge/Release-v1.0.1-10b981)](./CHANGELOG.md)
[![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local%20%C2%B7%20Zero%20OAuth-0284c7)](./PRIVACY.md)

**Stop opening dozens of emails one by one at month-end.** BillPack scans your active Gmail™ search results locally inside your browser and packages PDF invoices, tax receipts, XML/OFD e-invoices, and HTML receipts into one organized ZIP archive — **without OAuth mailbox permissions, third-party accounts, or cloud servers**.

> 🌐 **Official Website & Guides**:
> - **English Homepage**: [https://billpack.pages.dev/](https://billpack.pages.dev/)
> - **Why Zero-OAuth Matters (Comparison Guide)**: [https://billpack.pages.dev/gmail-invoice-downloader-no-oauth](https://billpack.pages.dev/gmail-invoice-downloader-no-oauth)
> - **日本語（電帳法・確定申告対応ガイド）**: [https://billpack.pages.dev/ja](https://billpack.pages.dev/ja)
> - **繁體中文（台灣電子發票與報帳整理指南）**: [https://billpack.pages.dev/zh-tw](https://billpack.pages.dev/zh-tw)

---

## Install Now

- **Google Chrome (and Chromium browsers)**: [Install from Chrome Web Store](https://chromewebstore.google.com/detail/jbiighkhmgjdjplmklfbjepgigdeljgo)
- **Microsoft Edge**: [Install from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cgapcnikmhgofpmnhamgehjphoeinnmp)

---

## Key Features

### 1. One-Click 20-Language Invoice Search
Instantly find invoices and receipts from Last Month, Last Quarter, This Year, or All Time across **20 built-in languages** (`English`, `日本語`, `繁體中文`, `简体中文`, `한국어`, `Deutsch`, `Français`, `Español`, `Italiano`, `Nederlands`, `Polski`, `Português (BR)`, `Svenska`, `Dansk`, `Čeština`, `Türkçe`, `Bahasa Indonesia`, `ไทย`, `Tiếng Việt`, `العربية`), plus custom keyword & Gmail query syntax support.

![BillPack 1-Click 20-Language Gmail Invoice Search](./assets/screenshot-1-quick-search.png)

### 2. Smart Clutter Filtering & Live Preview
Automatically skips calendar invites (`.ics`) and tiny signature/social logos (`< 15 KB`) while letting you toggle file types (`PDF`, `XML`, `OFD`, `JPG`, `PNG`) and inspect or restore any skipped attachment before packaging.

![BillPack Smart Junk Filter & Preview](./assets/screenshot-2-preview-filter.png)

### 3. Organized ZIP Archives + Accountant-Ready `Expense_Index.csv`
- Collision-proof date-prefixed filenames (`YYYY-MM-DD_filename`) with preserved original email timestamps (`mtime`) and Unicode NFC normalization.
- **Pro** unlocks custom folder/naming templates (including Japan Electronic Bookkeeping Act / 電子帳簿保存法 `YYYYMMDD_Vendor_Amount` format), **SHA-256 duplicate removal**, multi-part ZIP splitting, raw `.eml` archiving, and UTF-8 BOM `Expense_Index.csv` with automatic local currency/amount/invoice-number extraction.

![BillPack ZIP Archive & Expense Index CSV](./assets/screenshot-3-zip-and-csv.png)

### 4. Save Attachment-Free HTML Receipts & Clean Vector PDFs
Turn online SaaS, hotel, airline, and payment receipts that have no PDF attachment into sanitized, CSP-protected standalone `.html` receipts or watermark-free print-ready PDFs.

![BillPack HTML Receipt to Clean Vector PDF](./assets/screenshot-4-html-receipt-pdf.png)

---

## Privacy Architecture: 100% Local · Zero OAuth

Unlike cloud SaaS receipt tools that ask you to grant broad Google OAuth scopes (`gmail.readonly`) to remote servers, BillPack runs **strictly inside your browser's local memory**:

| Capability | Traditional Cloud OAuth Tools | BillPack |
| :--- | :--- | :--- |
| Google OAuth Login Required | Yes (`gmail.readonly` token stored on servers) | **No — Zero OAuth** |
| Emails / PDFs Uploaded to Cloud | Yes | **Never (100% local browser RAM)** |
| Account Signup Required | Usually | **No — works immediately on install** |
| Minimal Manifest V3 Permissions | Often broad | **Scoped strictly to `mail.google.com`** |

Read the full privacy and permission breakdown in [PRIVACY.md](./PRIVACY.md) or at [https://billpack.pages.dev/privacy](https://billpack.pages.dev/privacy).

---

## Pricing

- **Free Forever (`$0`)**: Up to **50 emails/month** (up to 50 per batch, resets on the 1st of every month, zero watermarks, no sign-in required; failed or canceled runs never consume quota).
- **Pro Plans** *(optional upgrade via Polar.sh)*:
  - **30-Day Pass**: `$6.99` one-time (no auto-renewal — ideal for tax season)
  - **Pro Annual**: `$19.99 / year` (`$1.67 / mo`, save 28% vs. quarterly passes)
  - **Pro Lifetime**: `$39` one-time payment (less than 2 years of Annual)

Full plan details: [https://billpack.pages.dev/#pricing](https://billpack.pages.dev/#pricing)

---

## Support, Bug Reports & Documentation

This public repository serves as the official **documentation hub, changelog, and public issue tracker** for BillPack (the extension's source code is proprietary).

- 🐛 **Report a bug or request a feature**: [Open an Issue](../../issues)
- 📚 **Support & FAQ**: [https://billpack.pages.dev/support](https://billpack.pages.dev/support)
- 📜 **Changelog**: [CHANGELOG.md](./CHANGELOG.md)
- 🔒 **Privacy & Permissions**: [PRIVACY.md](./PRIVACY.md)
- ✉️ **Direct Email**: `randallfelixfw@gmail.com`

---

<sub>Gmail™ is a trademark of Google LLC. BillPack is an independent browser extension and is not affiliated with, endorsed by, or sponsored by Google LLC.</sub>
