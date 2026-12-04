# How it works

Ring Data Sync uses separate spreadsheets for the demo and personal sync. Demo reports read fictional records. Personal reports read the data returned by your authorized Oura application.

![Activity diagram with four swimlanes: User, Google Sheets, Apps Script and Oura](https://github.com/user-attachments/assets/d057e4ee-b57e-42aa-a0bf-3067a1ebfb5a)

## Demo

**Run demo** requests Sandbox rows and writes the normalized response to **Raw Data from Oura**. The report tabs and **Year tracker** use the separate five-year **Example data** fixture. Repeating the import keeps one row per date.

## Personal setup

1. Register your own Oura application, save its credentials in Apps Script and complete OAuth consent.
2. Use **Sync the last four days** to check the connection. When Oura returns records, the reports switch to the personal source. An empty response cannot establish that switch.
3. Use **Import all available history** to scan backward in date windows. Pause and resume use the saved cursor.
4. Enable 30-minute polling after the first successful import. Scheduled runs can update recent dates with the spreadsheet closed. Use **Import a date range** for older corrections.

## Reports and monitoring

The five views cover days, weeks, months, quarters, and years. **Year tracker** summarizes the current year, and cycle starts can be entered manually. A missing observation stays blank, and a recorded zero is included in averages.

**Sync Runs** shows import outcomes and the active report source. A handled failure can notify a private mailbox you configure. Repeated failures of the same kind are suppressed until a successful run. [Setup and notifications](Setup-and-notifications#optional-private-failure-email) · [Acceptance record](Acceptance-Record)
