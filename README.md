# Python RPA & Automated Reporting Suite

> **Disclaimer:** Portfolio showcase repository. **No proprietary source code is exposed**, and all logs, metrics, and schedules shown below use **100% fictitious data**.

## What This Project Does
An end-to-end automation suite designed to eliminate repetitive manual work—extracting web reports, reconciling schedules across systems, and generating ready-to-send Word documents, Excel workbooks, and PowerPoint decks.

### Key Capabilities
- **Automated Web Extraction:** Uses **Playwright** and **Selenium** to collect and download operational reports automatically.
- **Data Reconciliation & Validation:** Cross-checks planned schedules vs. actual records using **Pandas** and **OpenPyXL**, applying business rules and flagging deviations.
- **Document & Deck Generation:** Automatically populates formatted `.docx` letters, multi-tab `.xlsx` analytics workbooks, and `.pptx` executive slides (`python-pptx`).
- **Deadline Monitoring:** Tracks compliance deadlines and prepares structured email alerts.

## Pipeline Overview (Fictitious Logs)
![Python RPA Pipeline Demo](./rpa_pipeline.png)

## Tech Stack
- **Automation & Scraping:** Python, Playwright, Selenium
- **Data & Office Automation:** Pandas, OpenPyXL, `python-docx`, `python-pptx`
