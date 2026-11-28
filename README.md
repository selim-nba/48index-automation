# The 48 Index update scheduler

Manual GitHub Actions workflows for [48index.com](https://48index.com).

Google Cloud Scheduler calls the protected completed-game importer every 15 minutes. For an additional check, open **Actions → Update completed NBA games → Run workflow** in this repository. The application decides whether a match window is active. Dormant invocations do not contact basketball providers. Active checks fetch only missing or incomplete final games, and stop frequent polling once the slate is complete. The website's independent daily safety check handles delayed corrections.

This repository contains no site source, basketball data, subscriber records, owner session or production-host credentials. The `FINAL_SYNC_KEY` repository secret authorizes only `POST https://48index.com/api/sync/finals`. Jobs use standard GitHub-hosted runners, no checkout, no dependencies, no artifacts and no AI model. They cannot SSH to a server or deploy the website.

Logs contain only operational counts and the next useful check time, never the key or response bodies with user data. Concurrent runs are serialized, with a second owner-checked lease in the application.

The workflow makes one POST per invocation. An HTTP error or timeout ends that invocation; a timeout leaves the write outcome uncertain. The next Google Scheduler check consults the importer's persisted next-due state and shared write lease. A successful JSON response containing errors also ends the invocation with a failure; it does not schedule or issue an immediate retry. The daily maintenance pass runs independently. Pending alone is not an error, and neither a later invocation nor a successful HTTP response proves that all games were imported; verify persisted data and freshness.
