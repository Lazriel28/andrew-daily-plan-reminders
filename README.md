# Andrew daily plan reminders

This small public repo wakes the reminder endpoint of Andrew's workout app every 5 minutes and records one keepalive date per day.

- App: https://andrew-daily-plan-aqp00m.freebuff.site
- Endpoint: `POST https://andrew-daily-plan-aqp00m.freebuff.site/api/push/run`
- Workflow: `.github/workflows/reminder-tick.yml`
- Secret: `PUSH_RUN_SECRET` (only in repo Actions secrets; never stored here)

The server decides if a reminder is due at the chosen time in America/New_York. No workout data, push subscriptions, or personal data are stored in this repo.
