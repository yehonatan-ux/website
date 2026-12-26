# ROI Calculator

Accessible Hebrew RTL Rough ROI calculator for workshopdigitaltools.com.

Formula: monthly volume × time saved (hours) × hourly cost × 12 − annual cost.
Missing data is shown as אין נתון, never invented.
Example: 4.33 × 2h × ₪160 × 12 = ₪16,627 gross/year.

## Usage logs

Events (`page_view`, `calculation`, `example_loaded`, `copy_summary`,
`clear`, `cta_click`) are stored in a local log in the visitor's browser
(`localStorage` key `roi-calculator-usage-log-v1`, capped at 500 events)
and can be downloaded as JSON via the "הורדת לוג שימוש" button. The
free-text task name is never logged — only numeric inputs and results.

To collect logs centrally, set `window.ROI_CALCULATOR_LOG_ENDPOINT` on
the host page to a URL that accepts POSTed JSON events; each event is
then also sent there via `sendBeacon`/`fetch` keepalive. Without an
endpoint, logs stay in each visitor's browser only.

## Homepage shortcut & contrast (2026-12-26)
Prominent yellow shortcut banner on the Wix homepage linking to
`#roi-calculator`, short Hebrew intro ("בקצרה: בודקים אם AI באמת משתלם"),
and a fixed light high-contrast palette (no dark-mode palette) so text
stays visible when embedded on Wix.

## Site header & back button (2026-12-26)
On Wix the calculator no longer opens as a full-screen overlay hiding the
site header: the embed inserts it into the page directly below the site
header, with one clear "חזרה לאתר" button (the duplicate in-calculator
shortcut bar, whose anchor did not work inside the embed, was removed).
Standalone, the calculator shows a site bar with the same back link.
