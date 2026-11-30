# Betrieb auf dem Schulserver (nginx, systemd, Auto-Update)

Diese Anleitung beschreibt, wie die Lernplattform **ohne Docker** auf dem Ubuntu-Schulserver läuft:
Node.js als systemd-Dienst hinter nginx mit HTTPS, Login über IServ und automatische Updates aus diesem
Repository. Die Docker-Variante mit Caddy steht in der [README](../README.md#3-auf-der-schul-subdomain-betreiben-docker).

> **Wichtig:** Alles, was auf `main` landet, ist wenige Minuten später für alle Schülerinnen und Schüler
> live. Pull Requests erst zusammenführen, wenn `npm run check`, `npm test` und das Durchklicken der
> Testseite erledigt sind. Auch hochgeladene ZIPs landen über den Workflow direkt auf `main`.

## Stand und offene Punkte (November 2026)

| Punkt | Wer | Stand |
|---|---|---|
| OAuth-Client in IServ anlegen | IServ-Admin (Herr Drescher) | angefragt |
| Web-Modul im IServ-Menü | IServ-Admin | angefragt |
| Subdomain mit A-Eintrag auf den Schulserver (Vorschlag: `lernen.humboldtschule-berlin.eu`) | Schul-IT | angefragt |
| Installation auf dem Schulserver | AG / Schul-IT | offen |
| SMTP-Konto für Feedback-Mails | Schul-IT | optional, später |

Die Adresse `informationstechnik-humboldt-gymnasium.github.io/humboldtlernt/` ist nur die **statische
Testseite** (GitHub Pages, ohne echten Login und ohne Datenbank). Sie bleibt davon unberührt. Für den
Schulserver lässt sich keine github.io-Adresse verwenden. Dafür braucht es eine eigene (Sub-)Domain.

## Überblick

```
Browser ──HTTPS──▶ nginx (Port 443, Let's Encrypt) ──▶ Node.js/Express (127.0.0.1:3000, Benutzer „lernseite“)
                                                        ├─ /opt/lernseite/data/lernseite.db   (SQLite)
                                                        └─ /opt/lernseite/.env                (Konfiguration, geheim)
IServ ◀── OAuth 2 / OpenID Connect (PKCE) ──▶ /auth/login, /auth/callback
GitHub ◀── git fetch alle 5 Minuten (systemd-Timer lernseite-update)
```

- Node.js 20 mit Express, SQLite über `better-sqlite3`, kein Build-Schritt
- Ressourcen: 1 CPU-Kern, 1 GB RAM und 10 GB Speicher reichen
- Nach außen offen: nur 80/443 (und SSH). Die App hört nur lokal auf Port 3000.
- Von IServ kommen Name, Benutzername, E-Mail und Rollen. Gespeichert wird zusätzlich der Lernfortschritt.
- Nicht im Repository und von Updates nie verändert: `.env` und `data/`.

## 1. IServ einrichten (IServ-Admin)

**OAuth-Client:** Verwaltung → System → Single-Sign-On → Hinzufügen → OAuth-Client

| Feld | Wert |
|---|---|
| Name | `humboldtlernt` |
| Weiterleitungs-URI | `https://<domain>/auth/callback` |
| Vertrauenswürdig | ja (sonst muss jede Person die Freigabe beim ersten Login bestätigen) |
| Scopes | OpenID, Profil, E-Mail, Rollen |

IServ zeigt danach Client-ID und Client-Secret an. Beide gehören **nur** in die `.env` auf dem Server.
Das Secret nicht per Mail und nie ins Repository.

**Web-Modul im IServ-Menü:** Verwaltung → System → Navigation → Hinzufügen

- Name: `Lernplattform`
- Adresse: `https://<domain>/auth/login`. Diese Adresse leitet sofort zur IServ-Anmeldung weiter. Wer in IServ
  angemeldet ist, landet ohne weitere Passworteingabe in der Plattform.
- Die genauen Felder des Web-Moduls sind aus der Anleitung eines anderen Anbieters (Edumaps) übernommen.
  Der Admin sieht sie in IServ selbst.

**Einbetten:** Die Seite sendet `Content-Security-Policy: frame-ancestors 'self'` (in `server.js`), das
Login-Cookie hat `SameSite=Lax`. Öffnet das Web-Modul die Seite **in einem neuen Tab**, funktioniert alles.
Soll IServ die Seite **eingebettet** anzeigen, müssen beide Stellen angepasst werden:
die IServ-Adresse in `frame-ancestors` ergänzen und das Cookie auf `SameSite=None; Secure` umstellen.
Das ist eine Änderung an gemeinsamen Dateien, also nur per Pull Request.

## 2. Installation (als root auf Ubuntu 22.04/24.04)

`<domain>` überall durch die echte Subdomain ersetzen. Die Subdomain muss vor Schritt e schon auf den Server
zeigen (`dig +short <domain>` liefert die öffentliche IP des Servers).

### a) Pakete und Node.js 20

```bash
apt update && apt install -y git nginx certbot python3-certbot-nginx sqlite3 build-essential
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt install -y nodejs
node -v
```

### b) Benutzer und Code

```bash
useradd --system --home /opt/lernseite --shell /usr/sbin/nologin lernseite
git clone https://github.com/Informationstechnik-Humboldt-Gymnasium/humboldtlernt.git /opt/lernseite
mkdir -p /opt/lernseite/data
chown -R lernseite:lernseite /opt/lernseite
chmod 700 /opt/lernseite/data
cd /opt/lernseite && runuser -u lernseite -- npm ci --omit=dev
```

### c) Konfiguration

```bash
cd /opt/lernseite
cp .env.example .env && chown lernseite:lernseite .env && chmod 600 .env
openssl rand -hex 32     # Ausgabe als SESSION_SECRET eintragen
nano .env
```

| Variable | Wert |
|---|---|
| `BASE_URL` | `https://<domain>` |
| `DOMAIN` | `<domain>` |
| `SESSION_SECRET` | Ausgabe von `openssl rand -hex 32` |
| `ISERV_URL` | Adresse des Schul-IServ, ohne `/` am Ende |
| `ISERV_CLIENT_ID`, `ISERV_CLIENT_SECRET` | aus dem OAuth-Client |
| `TEACHER_ROLES` | Rollen-ID der Lehrkräfte, z. B. `ROLE_TEACHER` (steht nach dem ersten Login unter `/admin`) |
| `ADMIN_USERS` | IServ-Benutzernamen oder E-Mails der Admins, kommagetrennt |
| `ROSTER_REQUIRED` | `true` = nur Schüler aus der Schülerliste, `false` = jedes IServ-Konto |
| `DEV_LOGIN` | **`false`** – sonst gibt es einen Test-Login ohne IServ |
| `PORT` | `3000` |
| `SMTP_*` | optional, siehe `.env.example` |

### d) App als Dienst

`/etc/systemd/system/lernseite.service`:

```ini
[Unit]
Description=Lernplattform humboldtlernt
After=network.target

[Service]
User=lernseite
WorkingDirectory=/opt/lernseite
EnvironmentFile=/opt/lernseite/.env
ExecStart=/usr/bin/node server.js
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/opt/lernseite/data

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now lernseite
curl -I http://127.0.0.1:3000
```

### e) nginx und HTTPS

`/etc/nginx/sites-available/lernseite`:

```nginx
server {
    server_name <domain>;
    client_max_body_size 10m;    # Schülerlisten-Upload

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Kein `X-Frame-Options DENY` setzen, denn die Lerneinheiten laufen in iframes derselben Seite.

```bash
ln -s /etc/nginx/sites-available/lernseite /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
certbot --nginx -d <domain> --redirect -m philipp.konstantin.gomann@humboldtschule-berlin.eu --agree-tos
certbot renew --dry-run
```

Firewall, falls `ufw` genutzt wird: `ufw allow OpenSSH && ufw allow 'Nginx Full'`. SSH **vor** dem
Aktivieren erlauben.

### f) Automatische Updates aus GitHub

Das mitgelieferte `update.sh` ist für die Docker-Variante. Für systemd gibt es dieses Skript:

`/usr/local/bin/lernseite-update.sh` (danach `chmod 700`):

```bash
#!/bin/bash
set -eu
cd /opt/lernseite
exec 9>/run/lernseite-update.lock
flock -n 9 || exit 0
g() { runuser -u lernseite -- git "$@"; }

g fetch -q origin main
ALT=$(g rev-parse HEAD)
NEU=$(g rev-parse origin/main)
[ "$ALT" = "$NEU" ] && exit 0

GEAENDERT=$(g diff --name-only "$ALT" "$NEU")
g reset -q --hard origin/main

if echo "$GEAENDERT" | grep -q '^package'; then
  runuser -u lernseite -- npm ci --omit=dev
fi
if echo "$GEAENDERT" | grep -qv '^lessons/'; then
  systemctl restart lernseite
fi
echo "Update ${ALT:0:7} -> ${NEU:0:7}"
```

`/etc/systemd/system/lernseite-update.service`:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/lernseite-update.sh
```

`/etc/systemd/system/lernseite-update.timer`:

```ini
[Timer]
OnBootSec=2min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now lernseite-update.timer
```

Neue oder geänderte Lerneinheiten (`lessons/`) liest die App laufend neu ein. Bei allen anderen
Änderungen (auch `content/`) startet sie kurz neu.

### g) Tägliche Sicherung der Datenbank

`/usr/local/bin/lernseite-backup.sh` (danach `chmod 700`):

```bash
#!/bin/bash
set -eu
ZIEL=/var/backups/lernseite
mkdir -p "$ZIEL" && chmod 700 "$ZIEL"
sqlite3 /opt/lernseite/data/lernseite.db ".backup '$ZIEL/lernseite-$(date +%F).db'"
chmod 600 "$ZIEL"/*.db
find "$ZIEL" -name 'lernseite-*.db' -mtime +14 -delete
```

`/etc/systemd/system/lernseite-backup.service` mit `Type=oneshot` und
`ExecStart=/usr/local/bin/lernseite-backup.sh`, dazu `lernseite-backup.timer` mit `OnCalendar=*-*-* 03:00`
und `Persistent=true`. Aktivieren mit `systemctl enable --now lernseite-backup.timer`. Den Ordner
`/var/backups/lernseite` zusätzlich ins normale Server-Backup aufnehmen, ebenso die `.env`.

## 3. Prüfen nach der Installation

- `systemctl status lernseite nginx` und `systemctl list-timers 'lernseite*'`
- `curl -I https://<domain>` liefert 200 oder eine Weiterleitung, mit gültigem Zertifikat
- `curl -I http://<domain>` liefert 301 auf https
- Auf der Startseite gibt es **keinen** Test-Login (`DEV_LOGIN=false`)
- Port 3000 ist von außen nicht erreichbar
- `ps -o user= -C node` zeigt `lernseite`, nicht `root`
- Erster Login über IServ klappt. Danach unter `/admin` die Rollen-IDs prüfen und `TEACHER_ROLES` anpassen.

## 4. Alltag

| Aufgabe | Befehl |
|---|---|
| Logs der App | `journalctl -u lernseite -f` |
| Logs der Updates | `journalctl -u lernseite-update` |
| Update sofort | `systemctl start lernseite-update` |
| Neustart | `systemctl restart lernseite` |
| `.env` geändert | `systemctl restart lernseite` |
| Backup zurückspielen | `systemctl stop lernseite`, Datei nach `/opt/lernseite/data/lernseite.db` kopieren, `chown lernseite:lernseite`, `systemctl start lernseite` |

**Häufige Fehler**

- *„IServ-Anmeldung ist nicht eingerichtet“*: `ISERV_URL`, `ISERV_CLIENT_ID` oder `ISERV_CLIENT_SECRET` fehlen in der `.env`.
- *Fehler nach dem IServ-Login (redirect_uri)*: Die Weiterleitungs-URI im OAuth-Client muss genau `BASE_URL` + `/auth/callback` sein.
- *Login klappt, aber man ist sofort wieder abgemeldet*: nginx reicht `X-Forwarded-Proto` nicht durch, oder `BASE_URL` beginnt nicht mit `https://`.
- *Dienst startet nicht*: `journalctl -u lernseite -n 50`. Oft fehlt `SESSION_SECRET` oder hat noch den Platzhalter `bitte-aendern`.
