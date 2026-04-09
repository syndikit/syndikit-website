# Deployment-Anleitung

Die Website ist eine **statische Astro-Site** — es gibt kein Backend, keine Datenbank, keine Laufzeitumgebung. Deployment bedeutet: einmal lokal bauen, dann die fertigen HTML/CSS/JS-Dateien auf den Webserver hochladen.

---

## Voraussetzungen (lokal)

- **Node.js** ≥ 18 ([nodejs.org](https://nodejs.org))
- **npm** (wird mit Node.js mitgeliefert)
- Ein FTP-Client oder SSH-Zugang zum Hoster

---

## Schritt 1 — Abhängigkeiten installieren

Einmalig nach dem ersten Auschecken des Repositories:

```bash
npm install
```

---

## Schritt 2 — Website bauen

```bash
npm run build
```

Das erzeugt den Ordner `dist/` mit der fertigen, statischen Website:

```
dist/
├── index.html
├── impressum/
│   └── index.html
├── datenschutz/
│   └── index.html
└── _astro/
    └── (CSS- und JS-Dateien)
```

---

## Schritt 3 — Dateien hochladen

### Option A: via SSH + rsync (empfohlen)

Wenn netzguerilla SSH-Zugang anbietet, ist `rsync` die schnellste und zuverlässigste Methode — es werden nur geänderte Dateien übertragen und alte Dateien automatisch entfernt.

```bash
rsync -avz --delete dist/ benutzername@server.netzguerilla.net:/pfad/zum/webroot/
```

Ersetze:
- `benutzername` → dein SSH-Benutzername beim Hoster
- `server.netzguerilla.net` → die SSH-Adresse deines Servers
- `/pfad/zum/webroot/` → das Verzeichnis, das vom Hoster als Webroot für `syndikit.de` konfiguriert ist (häufig `public_html/`, `www/` oder `html/`)

**Tipp:** Das `--delete`-Flag entfernt Dateien auf dem Server, die lokal nicht mehr existieren. Das ist wichtig, um veraltete Builds zu bereinigen.

### Option B: via FTP

Nutze einen FTP-Client wie [Cyberduck](https://cyberduck.io) (Mac/Windows, kostenlos) oder [FileZilla](https://filezilla-project.org).

1. Verbinde dich mit den FTP-Zugangsdaten von netzguerilla
2. Navigiere zum Webroot-Verzeichnis von `syndikit.de`
3. Lösche den bisherigen Inhalt (beim ersten Mal nicht nötig)
4. Lade den **Inhalt** des `dist/`-Ordners hoch — nicht den Ordner selbst, sondern alles darin

### Option C: via GitHub Actions (automatisch bei jedem Push)

Bei jedem Push auf `main` baut GitHub die Site und überträgt sie per FTP automatisch auf den Server — kein manueller Schritt mehr nötig.

#### Einrichtung (einmalig)

**1. FTP-Zugangsdaten als GitHub Secrets hinterlegen**

Gehe in deinem GitHub-Repository zu **Settings → Secrets and variables → Actions → New repository secret** und lege folgende Secrets an:

| Secret | Inhalt |
|---|---|
| `FTP_SERVER` | FTP-Server-Adresse von netzguerilla (z.B. `ftp.netzguerilla.net`) |
| `FTP_USERNAME` | dein FTP-Benutzername |
| `FTP_PASSWORD` | dein FTP-Passwort |

**2. Workflow-Datei committen**

Die Datei `.github/workflows/deploy.yml` liegt bereits im Repository. Sie wird automatisch von GitHub erkannt und ausgeführt.

#### Was passiert danach?

Bei jedem Merge in `main`:
1. GitHub checkt den Code aus
2. Baut die Site (`npm run build`)
3. Überträgt den `dist/`-Ordner per FTP auf den Server

Den Status siehst du im Repository unter **Actions**.

---

## Update-Workflow

Bei jeder Änderung an der Website:

```bash
npm run build
# dann Schritt 3 wiederholen
```

---

## Lokale Vorschau vor dem Upload

Um die gebaute Version lokal zu testen, bevor sie hochgeladen wird:

```bash
npm run preview
```

Öffne dann [http://localhost:4321](http://localhost:4321) im Browser.

---

## Häufige Probleme

**Die Seite zeigt eine 404-Fehlerseite für `/impressum` oder `/datenschutz`**

Der Hoster muss so konfiguriert sein, dass Anfragen an `/impressum` an `/impressum/index.html` weitergeleitet werden. Bei Apache-Servern geschieht das automatisch. Falls nicht, eine `.htaccess`-Datei im Webroot anlegen:

```
Options -Indexes
DirectoryIndex index.html
```

**CSS oder JS lädt nicht**

Prüfe, ob der Webroot korrekt gesetzt ist. Der Inhalt von `dist/` muss direkt im Webroot liegen — nicht in einem Unterordner wie `dist/` selbst.
