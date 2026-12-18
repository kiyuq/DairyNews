# Daily News — publishing contract

Public repository. Never publish personal information, private sources, credentials, personalized profiles, or copyrighted article text. Only public information with source links and original summaries.

Categories: ai-it, finance, events, weekly, jobs.

Each category has its own index.json, a JSON array. Write a standalone UTF-8 HTML report to CATEGORY/YYYY/MM/DD.html (or DD-morning.html, DD-evening.html for multiple editions). Use JST date. Then read the latest CATEGORY/index.json, preserve all existing entries, and add or replace the entry keyed by path. Format:

```json
[{"date":"2026-12-18","title":"Report title","path":"2026/12/18.html","summary":"Short public-safe summary"}]
```

The path is relative to its category. Do not add example records to the live index. Use GitHub connector create_file for new files and fetch_file + update_file with current SHA for existing files. Retry only after refetching if conflicts occur; report a failure rather than claiming publication. Prefer a single atomic commit using Git tree/commit/ref when supported. Verify saved files. Pages may deploy asynchronously; check Actions before claiming the public page is live. Site root: https://kiyuq.github.io/DairyNews/ . Search matches titles, summaries and dates, not full report text. noindex is not access control.
