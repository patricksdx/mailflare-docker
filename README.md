# Mailflare Docker

Docker Compose deployment for the self-hosted [Mailflare](https://github.com/hieunc229/mailflare) application.

## Configure

Copy `.env.example` to `.env` and set the public URL and mail hostname for your deployment:

```sh
cp .env.example .env
```

- `APP_URL`: public HTTPS URL of the Mailflare web app.
- `MAIL_HOSTNAME`: public mail hostname used for this Mailflare instance and its SMTP network alias.
- `SMTP_INBOUND_PORT`: SMTP listener port inside the container (normally `25`).
- `SMTP_URL`: outbound SMTP connection URL. The example uses Resend; provide the SMTP credentials required by your Resend account before relying on outbound email.

Keep `.env` private and do not commit real credentials.

## Deploy

The Compose file builds Mailflare from the upstream GitHub repository, persists application data in the `mailflare-data` volume, and exposes the web and SMTP ports to other services on the Docker network.

The external Docker network `mailflare-smtp` must already exist. For example:

```sh
docker network create mailflare-smtp
docker compose up -d --build
```

Publish the web service through a reverse proxy with HTTPS, forwarding to container port `3000`. Configure DNS so the `APP_URL` hostname resolves to that proxy. For inbound mail, point the mail domain's MX record to `MAIL_HOSTNAME` and make sure TCP port `25` reaches the SMTP gateway. The gateway and Mailflare must share the `mailflare-smtp` network.

The first visit to `APP_URL` may require completing Mailflare's setup flow.
