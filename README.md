# GA6 – The chart without a CSV

`report.json` holds the exact daily revenue read from my interactive chart (assignment `1e3b769f41ba8c732fbd7c48`, 12 dates), published automatically by my agent at 2026-12-16 21:57 UTC.

## How it was produced

An agent on my computer watched the GA6 page every 30 seconds. When the chart opened it loaded the chart in a headless browser (Playwright), recorded the data the page downloaded, read the chart library's in-memory data, hovered over every bar/point to read tooltips, and kept the value set that covered every date on the axis and agreed across sources (Claude double-checked when the sources were unclear).

This run: checked by Claude

`extract.txt` contains the extraction script and reproducible instructions. No sign-in links, tokens or e-mail addresses are stored here.
