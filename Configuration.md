Plaincooking is configurable via environmental variables.

| Variable                                    | Default               | Description |
|:--------------------------------------------|:----------------------|:------------|
| `PLAINCOOKING_LOGGING_LEVEL`                | `info`                | |
| `PLAINCOOKING_HTTP_ADDR`                    | `:8080`               | |
| `PLAINCOOKING_HTTP_TIMEOUT_HEADER`          | `1m`                  | |
| `PLAINCOOKING_HTTP_TIMEOUT_IDLE`            | `10s`                 | |
| `PLAINCOOKING_HTTP_TIMEOUT_READ`            | `1m`                  | |
| `PLAINCOOKING_HTTP_TIMEOUT_WRITE`           | `1m`                  | |
| `PLAINCOOKING_DATABASE_FILENAME`            | `plaincooking.sqlite` | |
| `PLAINCOOKING_DATABASE_JOURNALMODE`         | `delete`              | |
| `PLAINCOOKING_DATABASE_MIGRATION_TABLENAME` | `migrations`          | |
| `PLAINCOOKING_ASSET_CHUNK_SIZE`             | `64kb`                | |
| `PLAINCOOKING_OIDC_ISSUER`                  |                       | |
| `PLAINCOOKING_OIDC_CLIENT_ID`               |                       | |
| `PLAINCOOKING_OIDC_CLIENT_SECRET`           |                       | |
| `PLAINCOOKING_OIDC_REDIRECT_URL`            |                       | |
| `PLAINCOOKING_OIDC_SESSION_LIFETIME`        | `2h`                  | |