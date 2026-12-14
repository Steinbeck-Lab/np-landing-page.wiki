
# Natural Products Online – Landing Page

Landing page for the open resources of the [Steinbeck Group](https://cheminf.uni-jena.de/) (COCONUT, LOTUS, DECIMER, and others). It has a public page and a small admin area ("Content studio") for editing content.

- **Stack:** Node.js 24, Express, server-rendered EJS, SQLite. No build step and no separate database server.
- **Deployment:** Docker Compose, running behind the existing reverse proxy.
- **Data:** the SQLite database and the uploaded logos live in the Docker volume `np-data`.

## Links

| What | URL |
|---|---|
| Public site | `https://naturalproducts.net/` |
| Admin login | `https://naturalproducts.net/admin/login` |
| Health check | `https://naturalproducts.net/health` |

## Where it is deployed

- The code is on the VM at `/mnt/data/np-landing-page`.
- The VM sits behind the reverse proxy. The proxy terminates HTTPS and forwards to the app on port 80.
- **For VM access and credentials, contact:**
  - Nisha Sharma: nisha.sharma@uni-jena.de
  - Chandu Nainala: chandu.nainala@uni-jena.de

## Deploying

### Prerequisites
- Docker and Docker Compose on the VM.
- The reverse proxy:
  - forwards to the VM on port 80;
  - sets `X-Forwarded-Proto: https`;
  - is the only proxy in front of the app. If there are two hops, set `TRUST_PROXY=2`.

### First-time setup
```bash
cd /mnt/data/np-landing-page
git clone <repo-url> .        # skip if the code is already there

cat > .env <<EOF
SITE_ORIGIN=https://<your-domain>
SESSION_SECRET=$(openssl rand -hex 48)
TRUST_PROXY=1
EOF

docker compose up -d --build
docker compose ps             # wait until the status is "healthy"
```

Notes on `.env`:
- `SITE_ORIGIN` is the exact public URL, with `https://` and no trailing slash. A mismatch breaks login.
- `SESSION_SECRET` signs the login cookies. Keep it secret and never commit `.env`. Changing it only logs everyone out.

### Updating
```bash
cd /mnt/data/np-landing-page
git pull
docker compose up -d --build
```
Data in the `np-data` volume is kept across rebuilds. Do not run `docker compose down -v`, because it deletes the database and the uploaded logos.

### Useful commands
```bash
docker compose logs -f app    # view logs
docker compose restart app    # restart
docker compose ps             # status and health
```

## Admin user: create or reset

There is no default account and no signup page. Admins are managed only through the command line on the VM:

```bash
cd /mnt/data/np-landing-page
docker compose exec app node scripts/admin.js <username>
```

- The script asks for the password twice, with the input hidden.
- Username: 3–60 characters (letters, numbers, `.`, `_`, `-`).
- Password: 14–200 characters.
- **Create:** run it with a new username.
- **Reset:** run it with an existing username. The password is replaced and that user's active sessions are logged out.
- Run it again with a different username to add more admins.

## Editing page content

1. Go to `https://<your-domain>/admin/login` and log in.
2. On the dashboard (`/admin`) you can do two things.

**Page content** (the form on the dashboard):
- Hero eyebrow and headline, introduction, "About" headline and text.
- Contact name, email and postal address.
- GitHub, group website, privacy and legal notice URLs.
- Click **Save**. The changes go live immediately.

**Resources** (the cards on the public page):
- **Add:** click **+ Add resource**.
- **Edit:** click **Edit** on a resource. You can change its name, category and description, and upload or remove its logo.
- **Order:** lower order numbers appear first.
- **Visibility:** switch a resource between Published and Hidden. Hidden resources stay in the system but are not shown publicly.
- **Delete:** removes a resource permanently.


## Backup

All content is in the `np-data` Docker volume (`site.sqlite` plus the `uploads/` folder). Back up this volume before any major changes.

## Maintained by

[Steinbeck Group](https://cheminf.uni-jena.de), Friedrich Schiller University Jena. Code released under the MIT license.