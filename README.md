# Homepage Dashboard Hub (homepage-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Homepage.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/api/healthcheck` probes the configured upstream Homepage
  `/api/healthcheck` endpoint (default `http://127.0.0.1:3000`).
- **Webhook bridge**: `POST /v2/proxy/homepage-sso/api/webhook` normalizes Homepage event payloads
  (`type`/`action` or `event` strings; `service`/`bookmark`/`user`/`data` blocks):
  - services: `service-up`/`service-created`/`service-updated` (low), `service-deleted`/`service-event` (medium), `service-down`/`service-error` (high)
  - bookmarks: `bookmark-created`/`bookmark-updated` (low), `bookmark-deleted` (medium)
  - users / auth: `user-*`, `login-failed` (high), `login-success` (low)
  - config / error: `config-updated`, `config-error`, `error`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=homepage-sso --name="Homepage Dashboard Hub" \
  --adapter=homepage --upstream=http://127.0.0.1:3000 \
  --repo=https://github.com/yv-meng/homepage-sso --version=1.0.0
python3 test_deb_local.py homepage-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/homepage-sso.sock` | TOS platform proxy |
| `/usr/local/homepage-sso/data`, `logs` | config + audit logs |
| system user/group `homepage-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
