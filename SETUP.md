# Automatic room rates (test repo)

1. Copy these files into the test repo, keeping the folders (`.github` is hidden on some computers).
2. Import `rates.csv` into a new Google Sheet. Edit only `ap` and `room`; keep the ids.
3. In the sheet: File > Share > Publish to web > that tab > CSV. Copy the link. Anyone with the link can read it, so keep guest data out.
4. In GitHub: Settings > Secrets and variables > Actions > Variables. Add `RATES_CSV_URL` with that link.
5. Actions > Sync room rates > Run workflow. Change one price in the sheet, run again, and check the Rooms page.

Notes
- Runs about every 30 minutes; GitHub can delay scheduled runs, and Google can take a few minutes to refresh the published CSV.
- Covers Rooms page price chips only, not availability, other pages, meta descriptions or structured data.
- To move to Hotla later, replace the fetch in `scripts/sync_rates.py`; put its key in Actions **Secrets**.
