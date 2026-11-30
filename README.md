# Lernseite

Eine kleine Lernplattform für interaktive Lerneinheiten (HTML-Simulationen, Quizze …).
Schüler/innen melden sich **mit ihrem IServ-Konto** an, die Lernseite speichert, welche
Lerneinheiten sie erledigt haben, und Lehrkräfte sehen den Fortschritt ihrer Klassen.

- **Anmeldung über IServ (Single-Sign-On).** Das Passwort wird nur bei IServ eingegeben.
  Die Lernseite bekommt Benutzername, Name, E-Mail und Rollen, aber nie das Passwort.
- **Schülerliste** (CSV mit E-Mail, Name, Klasse) bestimmt, wer rein darf und in welcher Klasse er ist.
- **Lerneinheiten** sind einfach Ordner mit einer `index.html`. Neue Ordner erscheinen automatisch.
- **Fortschritt:** pro Schüler/in und Lerneinheit, Übersicht als Tabelle pro Klasse.
- **Physik nach dem Schulcurriculum (SchiC):** Klassenstufe wählen → Themenfeld → Thema mit
  **Verstehen** (Erklärung, Formeln, interaktive Simulation) und **Üben** (Aufgaben mit Feedback,
  Lösungsweg und Fortschritt). Klassen 7 bis 10 sind komplett: 12 Themenfelder laut SchiC, 45 Themen,
  343 Übungen und 17 interaktive Erklärungen.
- **TIMP (Wahlpflichtfach) nach dem Schulcurriculum:** Klasse 8 (Druck, Logische Schaltungen,
  Leitfähigkeit) und Klasse 9 (Informatik/Programmieren, Halbleiter): 24 Themen, 168 Übungen und
  11 interaktive Erklärungen, z. B. Logiklabor, Programmierlabor, Dioden- und Solarzellen-Labor.
- **Chemie nach dem Schulcurriculum:** Klasse 7 bis 10 mit allen 12 Themenfeldern (Feuer, Periodensystem,
  Gase, Wasser, Salze, Metalle, Säuren und Laugen, Stöchiometrie, Kohlenwasserstoffe, Alkohole,
  organische Säuren, Ester): 36 Themen, 252 Übungen und 10 interaktive Labore.
- **Biologie nach dem Schulcurriculum** (Zuordnung für Regellerner): Klasse 7 (Zelle, Ökosystem Wald,
  Sexualität), 8 (Stoffwechsel), 9 (Gesundheit und Krankheit, Nervensystem) und 10 (Entwicklung des
  Menschen, Genetik, Evolution): 31 Themen, 217 Übungen und 3 interaktive Erklärungen (Zellen-Explorer,
  Blutgruppen-Labor, Kreuzungs-Labor). Das Themenfeld Sexualität in Klasse 7 ist vorerst gesperrt
  (`"gesperrt": true` in seiner `themenfeld.json`): sichtbar, aber nicht aufrufbar.
- **Ethik (ab Klasse 9 Ethik/Philosophie) nach dem Schulcurriculum:** alle 17 Unterrichtsthemen, Klasse 7/8
  (moralische Regeln, Gewissen, Glück, Toleranz, Tierethik, Gerechtigkeit, Naturethik, Medien) und 9/10 (Kant und
  Utilitarismus, angewandte Ethik, Relativismus, Vertragstheorien, Strafe, Medienethik, Wahrheit und Skepsis,
  Gottesfrage, Ästhetik): 34 Themen, 238 Übungen und 3 interaktive Erklärungen (Gefangenendilemma,
  Nutzenkalkül und Menschheitszweckformel, praktischer Syllogismus). Die Übungen prüfen Begriffe, Positionen und
  Argumente – keine Meinungen.
- **Englisch (Klasse 5–10) nach dem Schulcurriculum:** alle 18 ausgearbeiteten Pflichtmodule (UK, Wales, London,
  Schottland, USA, New York, Einwanderung, Australien, Bewerbung, Medien, Lektüre), Grammatik von to be bis
  sentence transformation, Schreiben, Bild-, Film- und Textanalyse: 39 Themen, 273 Übungen und 4 interaktive
  Erklärungen (Zeitenmaschine, Satzbaukasten, Kamera-Labor, Bild-Labor).
- **Politik (Politische Bildung, Klasse 7–10) nach dem Schulcurriculum:** alle 8 Themenfelder (globalisierte Welt,
  Armut und Reichtum, Rechtsstaat, Migration, Demokratie in Deutschland, Konflikte, Europa, Soziale Marktwirtschaft):
  21 Themen, 147 Übungen und 4 interaktive Erklärungen – der **Bundestag in 3D** (Plenarsaal mit 630 Sitzen nach der
  Wahl 2025, Mehrheiten ausprobieren), Wahlsystem, Gesetzgebung und Markt. Neutral nach dem Beutelsbacher Konsens.
- **Informatik (Wahlpflicht Klasse 10) nach dem Schulcurriculum:** alle 4 Themenfelder (Informatiksysteme,
  algorithmisches Problemlösen mit Java und objektorientierter Modellierung, Informationen und Daten,
  Datenbanken mit SQL, Datenschutz und Datensicherheit): 21 Themen, 147 Übungen und 4 interaktive Erklärungen
  (SQL-Labor mit eigener kleiner SQL-Engine und Beispieldatenbank, Bit-Labor, Pixel-Labor, Objekt-Labor).
- **Sandbox:** freie Simulationen ohne Klassenstufen. Erste Simulation ist das **Schaltkreis-Labor**:
  Gleich- und Wechselspannungsquelle, Schalter, Lampe, einstellbarer Widerstand, Diode, Transistor (NPN)
  und Multimeter frei verdrahten, mit
  echter Schaltungsberechnung (Knotenpotenzialanalyse, Diode nach Shockley, Transistor nach Ebers-Moll), Stromfluss-Animation,
  Kurzschluss-Erkennung, Rückgängig, Speichern/Laden und Touch-Bedienung.
  Zweite Simulation: das **Logik-Labor** mit Schaltern, Tastern, Taktgeber, sieben Gattern (UND, ODER, NICHT,
  XOR, NAND, NOR, XNOR), Relais, Lampen, Decoder und 7-Segment-Anzeige, farbigen Leitungen, Beispielschaltungen
  und einer Wahrheitstabelle, die aus der Schaltung berechnet wird.
  Dritte Simulation: das **Atom- & Chemielabor** mit Periodensystem (alle 118 Elemente), Atom- und Isotopenbau,
  Energiestufen und Spektrallinien, Teilchenmodell der Aggregatzustände, Molecule Builder (Moleküle aus Atomen und
  Bindungen bauen, Valenzprüfung in vier Stufen, Erkennung bekannter Stoffe, Lernmodus mit 8 Aufgaben, drehbare
  3D-Ansicht nach dem Elektronenpaarabstoßungsmodell mit Three.js) und
  Formelrechner (molare Masse). Alle Module nutzen eine gemeinsame, dokumentierte Datengrundlage
  (`lessons/sandbox-chemielabor/DATEN.md`).
  Vierte Simulation: das **Netzwerk-Labor** (Network Builder): PCs, Server, Laptops, Smartphones, Switches, Access Points,
  Router und Firewalls verbinden, IPv4-Adressen, Subnetzmasken, Gateways, statische Routen, WLAN (SSID, Schlüssel,
  Reichweite) und Firewall-Regeln konfigurieren, Verbindungen mit Ping, HTTP oder HTTPS testen und Pakete Schritt für
  Schritt verfolgen (Hin- und Rückweg, MAC-Lernen), mit freiem Testmodus und sieben Lernaufgaben zur Fehlersuche
  (`lessons/sandbox-netzwerk/MODELL.md`).
  Fünfte Simulation: das **BioLab** mit eigener Übersicht und sechs Modulen: virtuelles Lichtmikroskop (zehn Präparate,
  Objektive 4×–100×, Fokus, Färbung, Auflösungsgrenze), Mikroorganismen (Amöbe, Pantoffeltierchen, Euglena, Bakterien,
  Größenvergleich), Viren (Modelle, Vermehrungszyklen, Vergleich mit Bakterien), Zellbiologie (Pflanzen-/Tierzelle,
  Diffusion, Osmose), Anatomie (Herz und Kreislauf, Atmung, Verdauung, Nervensystem) und Genetik (DNA-Modell, Erbgänge).
  Alle Bilder sind gezeichnete Schemata oder Modelle und als solche gekennzeichnet. Direktlinks wie `/sandbox/biolab#viren/zyklus`.
  Sechste Simulation: das **Physik-Labor** (`/sandbox/physiklabor`) mit Übersicht, Suche und Themenfilter und fünf Versuchen:
  freier Fall (ideal nach den Bewegungsgleichungen, mit Luftwiderstand numerisch), Wurfbewegung (waagerecht/schräg,
  Vergleichsbahnen), Kräfte und Reibung (Haft- und Gleitreibung, beschriftete Kraftpfeile), Federpendel (Dämpfung,
  Energie, gemessene und berechnete Periodendauer) und Optik-Labor (Sammel-/Zerstreuungslinse mit Hauptstrahlen,
  ebener Spiegel, Strahlengang mit verschiebbaren Spiegeln). Messwerte, Diagramme zum Ablesen und ein Lernmodus
  (Vermutung → Experiment → Ergebnis prüfen, gestufte Hinweise). Direktlinks wie `/sandbox/physiklabor#optik/spiegel`.
  Siebte Simulation: die **HTML-Sandbox** (`/sandbox/html`), ein Editor im Stil von VS Code mit Live-Vorschau:
  Explorer mit Projekten und Dateien, Tabs, Syntax-Hervorhebung, Autovervollständigung, Emmet, Formatieren, Suchen/Ersetzen,
  Minimap, Konsole und Inspektor (Klick in der Vorschau springt zum Code, der das Element erzeugt). Die Vorschau läuft
  abgeschottet im `<iframe sandbox>`. Speichern im Browser, ZIP und Teilen-Link mit dem Code im `#`-Teil der Adresse.
  Der Editor ist selbst geschrieben, ohne CDN (`lessons/sandbox-html/LIESMICH.md`).
- **Nur auf der Testseite (GitHub Pages):** ein simuliertes Schul-, Rollen- und Aufgabensystem mit simuliertem
  IServ-Login, Schüler-, Lehrer- und Adminbereich (Aufgaben, Abgaben, Feedback, Mitteilungen, Konten, Protokoll).
  Es läuft ohne Server im Browser und berührt die echte Lernseite nicht – siehe `testseite/README.md` und `testseite/SICHERHEIT.md`.
- **Weitere Fächer** lassen sich ohne Programmieren ergänzen (siehe Abschnitt 6).

> **Schnellstart:** Wie du das Projekt auf GitHub hochlädst und ohne IServ-Login testest,
> steht in [ANLEITUNG-GITHUB.md](ANLEITUNG-GITHUB.md).
>
> **Zusammenarbeit:** Die Regeln für Inhalte, IDs, Branches und Pull Requests stehen in
> [CLAUDE.md](CLAUDE.md). Claude-Sitzungen lesen sie automatisch, Menschen bitte auch.

---

## 1. Ausprobieren auf dem eigenen Rechner

Voraussetzung: [Node.js](https://nodejs.org) 20 oder neuer.

```bash
npm install
cp .env.example .env
```

In `.env` zum Testen setzen:

```
BASE_URL=http://localhost:3000
DEV_LOGIN=true
ROSTER_REQUIRED=false
```

Dann starten und <http://localhost:3000> öffnen:

```bash
npm start
```

Mit `DEV_LOGIN=true` gibt es einen Test-Login ohne IServ, bei dem man auch die Rolle
(Schüler/in, Lehrkraft, Admin) auswählen kann. **Im echten Betrieb muss `DEV_LOGIN=false` sein.**

---

## 2. IServ-Anmeldung einrichten (macht der IServ-Admin)

In IServ unter **Verwaltung → System → Single-Sign-On → Hinzufügen → OAuth-Client**:

| Feld | Wert |
|---|---|
| Name | z. B. `Lernseite` |
| Weiterleitungs-URI | `https://lernen.meine-schule.de/auth/callback` (eure Subdomain) |
| Vertrauenswürdig | ja (sonst muss jeder Schüler die Freigabe einmal bestätigen) |
| Scopes / Einschränkungen | **OpenID, Profil, E-Mail, Rollen** |

Danach zeigt IServ eine **Client-ID** und ein **Client-Secret**. Beides kommt in die `.env`:

```
ISERV_URL=https://meine-schule.de
ISERV_CLIENT_ID=...
ISERV_CLIENT_SECRET=...
```

Benutzte Adressen (fest eingebaut in `src/iserv.js`):

- Anmeldung: `ISERV_URL/iserv/oauth/v2/auth`
- Token: `ISERV_URL/iserv/oauth/v2/token`
- Benutzerdaten: `ISERV_URL/iserv/public/oauth/userinfo`

### Lehrkräfte und Admins

- **Lehrkraft** ist, wer in IServ eine der Rollen aus `TEACHER_ROLES` hat. Welche Rollen-IDs
  eure IServ liefert, steht nach dem ersten Login unter **/admin → Angemeldete Konten → IServ-Rollen**.
- **Admin** ist, wessen IServ-Benutzername oder E-Mail in `ADMIN_USERS` steht.
  Admins können die Schülerliste hochladen und alle Konten sehen.

---

## 3. Auf der Schul-Subdomain betreiben (Docker)

Ihr braucht einen Server (Schulserver oder gemieteter VPS) mit Docker, und die Subdomain
(z. B. `lernen.meine-schule.de`) muss per DNS auf diesen Server zeigen.

```bash
cp .env.example .env      # BASE_URL, DOMAIN, SESSION_SECRET, ISERV_… eintragen
openssl rand -hex 32      # Ausgabe als SESSION_SECRET verwenden
mkdir -p data && sudo chown 1000:1000 data
docker compose up -d --build
```

Caddy holt automatisch ein HTTPS-Zertifikat für `DOMAIN`. Die Datenbank liegt in `data/`,
die Lerneinheiten in `lessons/`. **Sichert den Ordner `data/` regelmäßig.**

Ohne Docker geht es auch: `npm install --omit=dev` und `npm start` hinter einem
Reverse-Proxy (nginx, Apache) mit HTTPS. Wichtig: der Proxy muss den `Host`-Header durchreichen.
Eine vollständige Anleitung dafür (nginx, systemd, Let's Encrypt, Auto-Update, Backup, IServ-Web-Modul)
steht in [`docs/BETRIEB.md`](docs/BETRIEB.md).

### Automatische Updates aus GitHub

Lege den **entpackten** Projektordner in ein GitHub-Repository (nicht die ZIP).
`.env` und `data/` stehen in der `.gitignore` und landen nie auf GitHub.

Auf dem Server einmalig:

```bash
sudo git clone https://github.com/DEIN-NAME/lernseite.git /opt/lernseite
cd /opt/lernseite
cp .env.example .env            # ausfüllen wie oben
mkdir -p data && sudo chown 1000:1000 data
chmod +x update.sh
docker compose up -d --build
```

Dann `crontab -e` und diese Zeile eintragen:

```
*/5 * * * * /opt/lernseite/update.sh >> /var/log/lernseite-update.log 2>&1
```

Ab jetzt prüft der Server alle 5 Minuten, ob es auf GitHub etwas Neues gibt.
Neue oder geänderte Lerneinheiten sind sofort online, bei Code-Änderungen startet
die Seite kurz neu. Konten, Fortschritt und Schülerliste bleiben dabei erhalten.

**Privates Repository?** Dann braucht der Server einen Lesezugriff. Am einfachsten
mit einem *Deploy Key*: auf dem Server `ssh-keygen -t ed25519 -f ~/.ssh/lernseite`,
den Inhalt von `~/.ssh/lernseite.pub` auf GitHub unter
**Settings → Deploy keys** (nur Lesen) eintragen und per SSH klonen:
`GIT_SSH_COMMAND="ssh -i ~/.ssh/lernseite" git clone git@github.com:DEIN-NAME/lernseite.git /opt/lernseite`,
danach `git config core.sshCommand "ssh -i ~/.ssh/lernseite"` im Ordner setzen.

---

## 4. Schülerliste

Unter **/admin** (nur Admins) als CSV hochladen oder einfügen, eine Zeile pro Schüler/in:

```
E-Mail;Name;Klasse
max.muster@meine-schule.de;Max Muster;10a
erika.beispiel@meine-schule.de;Erika Beispiel;10b
```

- Kopfzeile optional. Spalten werden an den Namen erkannt (`E-Mail`, `Name` oder `Vorname`/`Nachname`, `Klasse`).
- Trennzeichen `;`, `,` oder Tab. Ein IServ-Export (Benutzerliste als CSV) passt meist direkt.
- Die E-Mail muss die IServ-Adresse sein, denn die kommt beim Login von IServ zurück.
- Speichern ersetzt die ganze Liste. Bestehende Konten bekommen dabei ihre neue Klasse.
- **Keine Passwörter in die Liste schreiben.** Die braucht die Lernseite nicht.

Mit `ROSTER_REQUIRED=true` kommen nur Schüler/innen aus der Liste rein (Lehrkräfte und Admins immer).
Mit `false` darf jedes IServ-Konto rein, die Liste ordnet dann nur die Klassen zu.

### Feedback per E-Mail

In der Fußzeile jeder Seite steht **„Feedback & Fehler melden“** (`/feedback`). Dort wählt man aus, worum es geht
(Fehler, Inhalt falsch, Idee, Sonstiges), schreibt Betreff und Beschreibung und kann **freiwillig** Diagnosedaten
(Browser, Bildschirm, letzte Fehlermeldungen der Seite) und – angemeldet – Name und E-Mail für eine Antwort mitschicken.
Vor dem Senden sieht man genau den Text der E-Mail.

- Empfänger: `content/feedback.json` (oder `FEEDBACK_AN` in der `.env`).
- **Mit SMTP** (`SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, … in der `.env`, siehe `.env.example`) verschickt der Server die
  Mail für angemeldete Personen selbst (höchstens 5 pro Person und 40 insgesamt pro Stunde). Das Passwort gehört nur
  in die `.env`. Fehlt SMTP oder schlägt der Versand fehl, bereitet die Seite die E-Mail im eigenen E-Mail-Programm
  vor (mailto) und bietet „Text kopieren“ an. Dasselbe gilt ohne Anmeldung und auf der Testseite.
- Gespeichert wird nichts auf dem Server. Prüfung und Text der Mail: `public/feedback-kern.js`, Seite: `src/feedback.js`,
  Bedienung: `public/feedback.js`, Versand: `src/mailer.js`.

---

## 5. Lerneinheiten erstellen

Jede Lerneinheit ist ein Ordner in `lessons/`:

```
lessons/
  ohmsches-gesetz/
    index.html      ← der Inhalt (beliebiges HTML/JS, auch mehrere Dateien)
    lesson.json     ← Titel, Fach, …
    bild.png        ← weitere Dateien, relativ eingebunden
```

Am einfachsten `lessons/_vorlage` kopieren. Ordnernamen nur mit Kleinbuchstaben, Ziffern und `-`.
Ordner mit `_` am Anfang werden nicht angezeigt.

`lesson.json`:

```json
{
  "title": "Ohmsches Gesetz",
  "subject": "Physik",
  "description": "Kurzer Text für die Übersicht",
  "minutes": 15,
  "order": 10,
  "classes": ["10a", "10b"],
  "hidden": false
}
```

- `subject` gruppiert die Übersicht, `order` sortiert innerhalb des Fachs.
- `classes` (optional): nur diese Klassen sehen die Einheit. Weglassen oder `null` = alle.
- `hidden: true` blendet die Einheit aus.

**Fortschritt melden:** Wenn eine Einheit geschafft ist, ruft sie

```js
window.parent.postMessage({ type: 'lernseite:erledigt' }, '*');
```

auf. Sonst können Schüler/innen oben auf „Als erledigt markieren“ klicken.
Die Diodenschaltung meldet sich z. B. als erledigt, sobald alle vier Schalterstellungen ausprobiert wurden.

> Lerneinheiten laufen mit den Rechten der Lernseite. Legt daher nur Dateien von
> vertrauenswürdigen Personen (Lehrkräfte, Admins) in `lessons/`.

---

## 6. Fächer und Inhalte (Klassenstufen, Themen, Übungen)

Jedes Fach ist ein Ordner unter `content/` mit einer `stufen.json`, z. B. `content/physik/` und
`content/timp/`. Der Ordnername ist die Adresse (`content/timp` → `/timp`) und erscheint
automatisch im Menü und auf der Startseite. **Neues Fach:** Ordner anlegen, `stufen.json` mit
`"fach"` (Name), `"kurz"` (Menü), `"beschreibung"`, `"reihenfolge"` und den Klassenstufen schreiben,
dann Themenfelder und Themen wie unten. Themen- und Übungs-IDs müssen über **alle** Fächer
eindeutig sein (z. B. Präfix `timp-`), weil der Fortschritt über sie gespeichert wird.

**Fach mit Simulationen statt Klassenstufen** (z. B. `content/sandbox/stufen.json`): `"stufen": []` und
eine Liste `"simulationen"`. Jede Simulation ist eine Lerneinheit aus `lessons/` und erscheint auf der
Übersicht `/sandbox` und unter `/sandbox/<id>`. Eine neue Simulation (Mechanik, Optik, …) ist nur ein
weiterer Eintrag plus ein Ordner in `lessons/`:

```json
"simulationen": [
  { "id": "schaltkreis", "lesson": "sandbox-schaltkreis", "titel": "Schaltkreis-Labor",
    "untertitel": "Baue eigene elektrische Schaltungen …", "bereich": "Elektrizität", "icon": "gleichspannung" }
]
```

Aufbau am Beispiel Physik:

```
content/physik/
  stufen.json                        ← Klassenstufen (für 11/12 einfach ergänzen)
  klasse-9/
    3-06-elektrik/
      themenfeld.json                ← Nummer, Titel, Inhalte laut SchiC
      2-ohmsches-gesetz.json         ← ein Thema: Lernziele, Erklärung, Übungen
```

Eine Klassenstufe erscheint automatisch, sobald es für sie einen Ordner mit mindestens einem
Themenfeld gibt (deshalb sind 5 und 6 ausgeblendet). Ein Themenfeld ohne Themen wird als
„In Vorbereitung“ mit den SchiC-Inhalten angezeigt.

In Erklärtexten kannst du Aufzählungen mit Zeilen schreiben, die mit `- ` beginnen. Programmcode
steht im Text in doppelten Backticks (` ``x = 1`` `), ganze Programme als eigener Absatz zwischen
zwei Zeilen mit ```` ``` ```` (ohne Leerzeilen im Programm).

**Ein Thema** (`<name>.json`) enthält:

| Feld | Bedeutung |
|---|---|
| `id`, `titel`, `kurz`, `reihenfolge` | Kennung (eindeutig), Name, Kurzbeschreibung, Sortierung |
| `lernziele` | `[{ "id": "lz1", "niveau": "E", "text": "…" }]` |
| `verstehen` | `einstieg`, `abschnitte` (`titel`, `text`), `formeln` (`formel`, `bedeutung`), `merksatz`, `alltag` |
| `interaktiv` | Ordnernamen aus `lessons/`, die auf der Verstehen-Seite eingebettet werden |
| `vertiefung` | weitere Lerneinheiten „für Schnelle“ |
| `uebungen` | Liste der Übungen (siehe unten) |

**Formeln in Texten:** `` `R = U / I` `` (Formelschrift), `\frac{U}{I}` (Bruch, in JSON mit doppeltem
Backslash), `R_{ges}` (tiefgestellt), `10^{3}` (hochgestellt), `**fett**`, Leerzeile = neuer Absatz.

**Übungen** haben immer `id` (eindeutig), `typ`, `schwierigkeit` (`leicht`/`mittel`/`schwer`),
`lernziel`, `frage`, `erklaerung` (wird nach der Lösung gezeigt) und optional `hinweis`
(wird nach einer falschen Antwort gezeigt). Dazu je nach Typ:

| Typ | Felder |
|---|---|
| `single` | `optionen: [{ text, richtig?, feedback? }]`, genau eine richtig |
| `multi` | wie `single`, mehrere richtig |
| `zahl` | `loesung`, `einheit`, `alternativEinheiten` (z. B. `{ "mA": 0.001 }`), `toleranz` (Standard 0,02), `gegeben`, `gesucht`, `gesuchtSymbol`, `rechenweg: [Schritte]` |
| `text` | `musterloesung`, `stichworte: [{ aspekt, woerter: [...] }]` – Bewertung ohne KI: Stichwort-Check, Musterlösung, Selbsteinschätzung |
| `zuordnung` | `paare: [{ links, rechts }]`, `extraRechts` (Ablenker) |
| `reihenfolge` | `elemente` in richtiger Reihenfolge |

Die Lösungen werden **auf dem Server** geprüft und stehen nicht im Seitenquelltext.
Eine Übung zählt als gelöst, wenn sie richtig beantwortet wurde, bevor die Lösung angezeigt wurde.

**Neuen Aufgabentyp hinzufügen:** in `src/exercises.js` einen Eintrag in `TYPES` mit
`validate`, `render`, `check` und `solution` ergänzen. Formularfelder werden vom Browser
automatisch eingesammelt (`public/uebung.js`).

**Interaktive Erklärungen** sind normale Lerneinheiten in `lessons/` (z. B. `k9-ohmsches-gesetz`, `k7-stromkreis`, `k10-pendel`).
Mit `public/lesson-kit.css` und `public/lesson-kit.js` bekommen sie das gemeinsame Aussehen,
„Entdecke selbst“-Aufgaben und passen ihre Höhe automatisch an.

**Prüfen vor dem Hochladen:**

```bash
npm run check   # findet Tippfehler, doppelte IDs, fehlende Lösungen, kaputte Verweise
npm test        # automatische Tests (Übungslogik, Inhalte, Server)
```

Fehlerhafte Übungen werden beim Start übersprungen und im Log gemeldet. Der Rest läuft weiter.

---

## 7. Datenschutz (bitte mit der Schulleitung / dem DSB klären)

Gespeichert werden: IServ-Benutzername, Name, E-Mail, Klasse, IServ-Rollen, letzter Login,
welche Lerneinheit wann erledigt wurde sowie jeder Übungsversuch (Antwort, richtig/falsch,
Zeitpunkt). Lehrkräfte sehen pro Klasse nur den Fortschritt in Prozent. Keine Passwörter, keine Tracking-Dienste,
keine externen Skripte (die Seite lädt nichts von fremden Servern).
Der Login-Cookie ist technisch notwendig und läuft nach 12 Stunden ab.
Feedback wird nur auf Wunsch per E-Mail verschickt (Diagnosedaten und Name nur mit Häkchen) und nicht gespeichert;
die letzten Fehlermeldungen einer Seite liegen dafür nur im sessionStorage des Tabs.

Für den Betrieb an einer Schule braucht ihr in der Regel die Zustimmung der Schulleitung,
einen Eintrag ins Verzeichnis der Verarbeitungstätigkeiten und ggf. einen Vertrag zur
Auftragsverarbeitung mit dem Hoster. Konten entfernen geht über die Datenbank
(`DELETE FROM users WHERE username = '…'`, der Fortschritt wird mitgelöscht).

**Impressum und Datenschutzerklärung** stehen unter `/impressum` und `/datenschutz` (ohne Anmeldung,
in der Fußzeile jeder Seite verlinkt). Name, Anschrift und E-Mail der verantwortlichen Person kommen aus
`content/impressum.json`; solange etwas fehlt, zeigt die Seite „wird ergänzt“ und `npm run check` warnt.
Die Texte stehen in `src/rechtliches.js` und beschreiben genau die oben genannten Daten.

---

## Aufbau

```
server.js          Routen: Login, Übersicht, Lerneinheiten, Fortschritt, Verwaltung
src/config.js      liest .env
src/db.js          SQLite-Datenbank (data/lernseite.db)
src/iserv.js       IServ-Login (OAuth 2 mit PKCE)
src/lessons.js     liest die Ordner in lessons/
src/views.js       HTML der Seiten
src/faecher.js     lädt alle Fächer aus content/, Klassenstufen, Fortschritt
src/exercises.js   Übungs-Engine (Aufgabentypen, Bewertung)
src/views-fach.js  Seiten eines Fachs (Klassenstufe, Themenfelder, Verstehen, Üben)
src/markup.js      Formel-Auszeichnung für Texte
public/style.css   Aussehen (hell/dunkel automatisch)
public/uebung.js   Übungen im Browser (Abschicken, Feedback)
public/lesson-kit.*  gemeinsame Bausteine der interaktiven Erklärungen
content/<fach>/    Inhalte je Fach nach SchiC (physik, chemie, biologie, timp)
test/              automatische Tests (npm test)
```

| Adresse | Zweck |
|---|---|
| `/` | Login bzw. Übersicht der Lerneinheiten |
| `/lektion/<name>` | Lerneinheit mit „Erledigt“-Knopf |
| `/inhalt/<name>/…` | Dateien der Lerneinheit (nur angemeldet) |
| `/admin` | Fortschritt pro Klasse (alle Fächer und Lerneinheiten), Schülerliste, Konten |
| `/<fach>` | Klassenstufe wählen, z. B. `/physik`, `/timp` |
| `/<fach>/<stufe>` | Themenfelder und Themen einer Klassenstufe |
| `/<fach>/<simulation>` | Simulation eines Fachs ohne Klassenstufen, z. B. `/sandbox/schaltkreis` |
| `/<fach>/<stufe>/<thema>` | Verstehen; `…/ueben` = Übungen |
| `POST /api/uebung/<id>` | `{ "antwort": {…} }` → Bewertung; `/loesung`, `/selbst` |
| `POST /api/verstanden/<thema>` | „Ich habe es verstanden“ |
| `/api/ich` | eigene Daten und Fortschritt als JSON |
| `POST /api/fortschritt` | `{ "slug": "...", "done": true }` |
