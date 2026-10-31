# Accord recovery

Private operational backups for Accord. Each daily backup is encrypted with AES-256-GCM and restored into a disposable PostgreSQL 18 database before upload. No plaintext backups or secrets are uploaded. Artifacts expire after seven days; each is capped at 20 MiB. The job stops after six minutes and uses a standard Linux runner. No paid services are configured here. Account-wide free Actions allowance is shared with other private repositories.
