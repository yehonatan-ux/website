# ROI Calculator

Accessible Hebrew RTL return-on-investment calculator for
workshopdigitaltools.com, revised after QA on 2026-12-27.

Questionnaire: process (optional), people, frequency per week/month
(week converts ×4.33), current duration in minutes/hours, expected AI
saving 10–70% (conservative 30% default, including checking time) with
derived minutes saved, optional measured minutes override, hourly value
(employee full cost vs self-employed billing/time value before VAT),
optional one-time setup/training and annual licence costs, or a
"don't know" break-even budget.

Result leads with first-year net (or annual value before costs),
hours/month, rounded payback, plain-Hebrew return per shekel, half-saving
sensitivity, and maximum worthwhile annual budget. Missing data is shown
as אין נתון, never invented. Absurd values trigger a likely-typo warning
instead of a confident verdict. Example: weekly 2h report at ₪160/h =
₪16,627 gross/year.

## Recommendation download

"הורדת המלצה" generates a client-side PDF (no server) named
`hamlatza-yehonatan-shalem.pdf`, branded יהונתן שלם · ייעוץ והטמעת AI
לארגונים, with the entered process, assumptions, net/range result, next
step, Calendly and site links. It is a sharp rendered page inside the PDF
(not selectable text), chosen for reliable Hebrew RTL rendering in every
browser without embedding a Hebrew font.

## Usage logs

Events (`page_view`, `calculation`, `example_loaded`, `copy_summary`,
`clear`, `recommendation_download`, `cta_click`) are stored in a local
log in the visitor's browser (`localStorage` key
`roi-calculator-usage-log-v1`, capped at 500 events). There is no log
download button in the user interface. The free-text process name is
never logged — only numeric inputs and results. To collect logs
centrally, set `window.ROI_CALCULATOR_LOG_ENDPOINT` on the host page;
without an endpoint, logs stay in each visitor's browser only.
