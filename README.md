# Docker PHP image

Based on official Docker PHP images.

Optimized for small instances. Allows passing Apache tuning via env variables.
Enables email sending via msmtp (PHP `sendmail_path`).

Extra PHP features enabled:
- MySQL (`mysqli`)
- GD (with JPEG and WebP support)
- EXIF
- Zip

Extra Apache modules enabled:
- rewrite
- remoteip

## Available Tags

| Tag    | PHP Version | Notes                        |
|--------|-------------|------------------------------|
| `8.5`  | 8.5         | Active, auto-tracks upstream |

CI also pushes dated snapshot tags: `8.5-YYYYMMDD-<run_id>`.

## CI Builds

- **8.5**: Monthly schedule (1st of month, 06:00 UTC) + push to `main` + manual dispatch

Built for `linux/amd64` and `linux/arm64` in a single multi-arch step.

## Usage

Pull the image:

```bash
docker pull kurmisrainas/php:8.5
```

### Apache Tuning (via environment variables)

| Variable                          | Default |
|-----------------------------------|---------|
| `APACHE_KEEP_ALIVE`               | On      |
| `APACHE_MAX_KEEP_ALIVE_REQUESTS`  | 10      |
| `APACHE_KEEP_ALIVE_TIMEOUT`       | 1       |
| `APACHE_START_SERVERS`            | 1       |
| `APACHE_MIN_SPARE_SERVERS`        | 1       |
| `APACHE_MAX_SPARE_SERVERS`        | 2       |
| `APACHE_MAX_REQUEST_WORKERS`      | 4       |
| `APACHE_MAX_CONNECTIONS_PER_CHILD`| 200     |

### Email

msmtp is configured by default to send via port 25 (no TLS, no auth) to host `mail`.
`sendmail_path` uses `--read-envelope-from`, so the envelope-from address is taken from the message `From` header (each site's domain comes from the application).
Override by replacing `/etc/msmtprc` or mounting your own config.