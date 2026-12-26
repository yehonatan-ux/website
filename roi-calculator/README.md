# ROI Calculator

Accessible Hebrew RTL calculator for workshopdigitaltools.com, rewritten
in simple Hebrew after QA on 2026-12-27 for a low-level reader.

One time system only: current duration and optional measured saving are
entered as hours + minutes fields and echoed in words (שעה וחצי,
שעתיים, 45 דקות). Frequency is one unit only — times per month
(helper: once a week write 4, twice a week write 8). No week/month or
minutes/hours toggles. Entering a measured saving disables and greys
the saving-percent slider with an explicit note. Example load and clear
reset every field, note, slider and result.

Plain language throughout: כמה עולה שעת עבודה של אדם אחד, מה נשאר
לכם ביד בשנה הראשונה, כמה כסף תחסכו בשנה לפני שמשלמים על הפתרון,
על כל שקל שתשקיעו יחזרו כ־X שקלים (gross return, including the
shekel invested), עד כמה כדאי לשלם בשנה, and ואם טעינו והחיסכון
קטן בחצי? with a full explanatory sentence. Durations are formatted
in words, payback is rounded to whole months and capped at
יותר מ־3 שנים — כנראה לא משתלם. Empty and filled result labels are
identical. Missing data is אין נתון, never invented; absurd values
trigger a likely-typo warning. Example: weekly 2-hour report at
₪160/h, all of it saved via the measured-time fields = ₪16,627/year
before costs (frequency field shows 4.33 for once a week).

## Recommendation download

"הורדת המלצה" generates a client-side PDF (no server) named
`hamlatza-yehonatan-shalem.pdf`, branded יהונתן שלם · ייעוץ והטמעת AI
לארגונים, with the entered process, assumptions in simple Hebrew,
result, next step, Calendly and site links. It is a sharp rendered
page inside the PDF (not selectable text), chosen for reliable Hebrew
RTL rendering in every browser without embedding a Hebrew font.

## Usage logs

Events (`page_view`, `calculation`, `example_loaded`, `copy_summary`,
`clear`, `recommendation_download`, `cta_click`) are stored in a local
log in the visitor's browser (`localStorage` key
`roi-calculator-usage-log-v1`, capped at 500 events). There is no log
download button in the user interface. The free-text process name is
never logged — only numeric inputs and results. To collect logs
centrally, set `window.ROI_CALCULATOR_LOG_ENDPOINT` on the host page;
without an endpoint, logs stay in each visitor's browser only.
