# PRM Google Drive Backup

OAuth-linked Google Drive backups for panel servers.

Modes: Wings archive upload (preferred) or ZIP of the volume tree with ignore rules. Manual run and cron schedules (hourly / twice daily / daily) via the admin cron URL.

Publisher OAuth client: `PRM_GDRIVE_CLIENT_ID`, `PRM_GDRIVE_CLIENT_SECRET`. Callback: `{APP_URL}/extensions/prmgoogledrive/oauth/callback`.

Optional Wings backup mount: `/peto-backups` (read-only).

## Install

```bash
blueprint -install prmgoogledrive
```
