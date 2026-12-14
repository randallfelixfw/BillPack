# Changelog

All notable changes to **BillPack** (Chrome Web Store & Microsoft Edge Add-ons) are documented here.

## [1.0.1] — 2026-12-14

### Free Tier & Usability
- **Doubled Free Forever Quota**: Expanded the monthly Free tier from 25 emails/month to **50 emails/month** (50 per batch, auto-resets on the 1st of each month, failed/canceled runs never deduct quota).
- **Clearer Store Metadata (20 Locales)**: Refined extension titles and short descriptions across all 20 supported languages for better clarity and discoverability.

### Security & Reliability Hardening
- **Exported HTML Receipt Hardening**: Strengthened HTML receipt sanitization with fixed-point nested-tag removal, slash-delimited attribute & `srcset` URL checks, `<style>` isolation in print view, and strict `Content-Security-Policy` headers on exported standalone `.html` receipts.
- **Corrupted Attachment Protection**: Added binary & `Content-Type` validation (`text/html`, `application/xhtml+xml`) to fallback attachment fetches so Gmail error or session-expiry pages are never saved as corrupted PDFs or counted against Free quota.
- **Full 20-Market Date & Pagination Coverage**: Extended Gmail localized date parsing and Older/Newer pagination matching to all 20 supported languages, including Thai Buddhist Era (`พ.ศ.`), Arabic-Indic digits (`٠-٩`), Levantine Arabic months, Vietnamese `thg`/`tháng`, Czech spaced dates, and locale-aware `DD/MM/YYYY` handling.
- **Filename & CSV Export Defenses**: Stripped Unicode BiDi override characters (`\u202E`) from archive filenames and strengthened `Expense_Index.csv` formula-injection neutralization for leading whitespace/newlines.
- **Concurrency & Stability**: Locked scan/download/license actions against double-click races, isolated active Gmail tab IDs across mid-run tab switches, added 15s network timeout to Polar license verification, and fixed review routing for Edge users who installed from Chrome Web Store.

## [1.0.0] — 2026-12-04

### Initial Production Release
- Published on **Chrome Web Store** and **Microsoft Edge Add-ons**.
- 100% local, zero-OAuth Gmail™ invoice & receipt attachment scanning and ZIP packaging.
- 20-language UI with built-in Side Panel language switcher and 20-language cross-border invoice search.
- Smart clutter filter (skips `.ics` invites and `< 15 KB` signature logos), HTML receipt archiving & watermark-free vector PDF print view.
- Pro plans powered by Polar.sh: unlimited cross-page scanning, `Expense_Index.csv` summary export, SHA-256 deduplication, custom folder/naming templates (including Japan Dencho-ho `YYYYMMDD_Vendor_Amount`), raw `.eml` archiving, and automatic multi-part ZIP splitting.
