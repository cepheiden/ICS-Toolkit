# ICS Kalender-Validator & Reparatur

Ein browserbasiertes Tool zum Analysieren, Validieren und Reparieren von iCalendar-Dateien (.ics) nach dem RFC 5545 Standard.

**Besonders nützlich für die Migration von Outlook zu Google Calendar** – exportierte ICS-Dateien aus Outlook enthalten häufig Formatierungsfehler, fehlende Zeitzonen und proprietäre Kategoriefarben, die beim Import in Google Calendar zu Problemen führen. Dieses Tool erkennt und behebt diese Probleme automatisch und überträgt dabei auch die Outlook-Terminfarben korrekt nach Google Calendar.

## Features

- **Dateianalyse & Validierung** – Über 20 Prüfregeln nach RFC 5545 (BOM, Zeilenumbrüche, VCALENDAR-Struktur, UIDs, Datumsformate, RRULE-Regeln u.v.m.)
- **Automatische Reparatur** – Fehlerhafte ICS-Dateien werden automatisch korrigiert (fehlende Pflichtfelder, ungültige Zeilenumbrüche, doppelte Properties etc.)
- **Zeitzonen-Reparatur** – Erkennung und Korrektur fehlender oder ungültiger Zeitzonen-Referenzen (VTIMEZONE/TZID), die häufig bei Outlook-Exporten auftreten
- **Terminfarben-Übertragung** – Outlook-Kategoriefarben werden automatisch auf die 11 Google Calendar-Farben gemappt. Unterstützt deutsche und englische Kategorienamen sowie benutzerdefinierte Farben mittels perceptualem Farbabgleich (Redmean-Algorithmus)
- **Ereignisvorschau** – Tabellarische Darstellung aller Events mit Kategorie, Farbindikator, Zusammenfassung, Start-/Endzeit und UID
- **Google Calendar Import** – OAuth 2.0 Authentifizierung, Kalenderauswahl und Batch-Import mit Fortschrittsanzeige
- **Drag & Drop** – Einfacher Datei-Upload per Drag & Drop
- **Dark Mode** – Automatische Anpassung an Systemeinstellungen
- **100% clientseitig** – Keine Serverkomponente, läuft vollständig im Browser

## Tech Stack

- HTML5 / CSS3 / Vanilla JavaScript (ES6+)
- Google Calendar API v3 & Google Identity Services
- SQL.js (SQLite im Browser für Import-Logging)

## Verwendung

Keine Installation erforderlich. Die Datei muss jedoch über einen **Webserver** ausgeliefert werden, da die Google OAuth-Anmeldung und externe Skripte nicht über `file://` funktionieren.

### Schnellstart mit Python

```bash
# In das Verzeichnis mit der HTML-Datei wechseln
cd /pfad/zu/ICS-Toolkit

# Lokalen Webserver starten
python3 -m http.server 8000
```

Dann im Browser `http://localhost:8000/ics-validator.html` öffnen.

> **Alternativ** funktioniert jeder andere lokale Webserver, z.B. `npx serve`, VS Code Live Server Extension oder ein beliebiger Apache/Nginx.

### Workflow

1. ICS-Datei per Drag & Drop oder Dateiauswahl hochladen
2. Validierungsergebnisse prüfen (Fehler, Warnungen, Hinweise)
3. Gewünschte Reparaturen auswählen und anwenden
4. Reparierte Datei herunterladen oder direkt in Google Calendar importieren

## Google Calendar API einrichten

Um Termine direkt in Google Calendar zu importieren, wird eine OAuth 2.0 Client-ID benötigt. So richtest du sie ein:

### 1. Google Cloud Projekt erstellen

1. Öffne die [Google Cloud Console](https://console.cloud.google.com/)
2. Erstelle ein neues Projekt (oder wähle ein bestehendes aus)
3. Notiere dir die Projekt-ID

### 2. Google Calendar API aktivieren

1. Navigiere zu **APIs & Services** → **Library**
2. Suche nach **Google Calendar API**
3. Klicke auf **Aktivieren**

### 3. OAuth-Zustimmungsbildschirm konfigurieren

1. Gehe zu **APIs & Services** → **OAuth consent screen**
2. Wähle **Extern** als User-Type (oder **Intern** bei Google Workspace)
3. Fülle die Pflichtfelder aus (App-Name, Support-E-Mail)
4. Unter **Scopes** füge hinzu: `https://www.googleapis.com/auth/calendar`
5. Unter **Test users** füge deine Google-E-Mail-Adresse hinzu (solange die App im Test-Modus ist)

### 4. OAuth 2.0 Client-ID erstellen

1. Gehe zu **APIs & Services** → **Credentials**
2. Klicke auf **+ CREATE CREDENTIALS** → **OAuth client ID**
3. Wähle als Anwendungstyp: **Web application**
4. Unter **Authorized JavaScript origins** trage die URL ein, unter der du das Tool aufrufst:
   - Für lokale Nutzung: `http://localhost` (oder `http://localhost:PORT`)
   - Für gehostete Nutzung: die entsprechende Domain (z.B. `https://example.com`)
5. Klicke auf **Erstellen** und kopiere die **Client-ID** (Format: `xxxxx.apps.googleusercontent.com`)

### 5. Im Tool verwenden

1. Öffne `ics-validator.html` im Browser
2. Lade eine ICS-Datei hoch und repariere sie bei Bedarf
3. Im Abschnitt **Google Calendar Import** die Client-ID einfügen
4. Auf **Mit Google verbinden** klicken und den OAuth-Zugang autorisieren
5. Zielkalender auswählen und Import starten

> **Hinweis:** Die Client-ID wird lokal im Browser gespeichert (localStorage) und muss nur einmalig eingegeben werden. Es werden keine Daten an einen Server übertragen – die gesamte Kommunikation läuft direkt zwischen deinem Browser und der Google API.

### Troubleshooting

- **Popup-Blocker:** Die Google-Anmeldung öffnet ein Popup-Fenster. Stelle sicher, dass dein Browser Popups für die Seite erlaubt. Falls die Verbindung nicht startet, prüfe ob ein Popup blockiert wurde (meist ein Symbol in der Adressleiste) und erlaube es.
- **Token-Refresh Timeout:** Bei längerer Nutzung kann der Zugangstoken ablaufen. Das Tool versucht automatisch, den Token zu erneuern (Timeout: 15 Sekunden). Falls ein „Token-Refresh Timeout"-Fehler erscheint, klicke erneut auf **Mit Google verbinden**, um eine neue Sitzung zu starten. Auch hier muss das Popup erlaubt sein.
- **Drittanbieter-Cookies:** Einige Browser blockieren standardmäßig Drittanbieter-Cookies, was die Google-Authentifizierung stören kann. Falls die Anmeldung fehlschlägt, erlaube Cookies von `accounts.google.com` in den Browser-Einstellungen.
- **Lokale Datei (file://):** Die Google OAuth-Anmeldung funktioniert **nicht** bei direktem Öffnen als lokale Datei (`file://`). Das Tool muss über einen Webserver ausgeliefert werden, z.B. mit `python3 -m http.server 8000` und dann `http://localhost:8000` aufrufen.

## Unterstützte Prüfungen

| Kategorie | Prüfung |
|-----------|---------|
| Struktur | BOM, Zeilenumbrüche (CRLF), VCALENDAR-Wrapper, VERSION, PRODID |
| Events | UID (Pflicht & Eindeutigkeit), DTSTAMP, DTSTART/DTEND, Datumsreihenfolge |
| Properties | Duplikate, Zeilenlänge, Leerzeilen, Encoding, Unfolding |
| Zeitzonen | VTIMEZONE-Blöcke, TZID-Referenzen, fehlende Zeitzonen-Definitionen |
| Wiederholung | RRULE-Syntax, FREQ, BYDAY, UNTIL/COUNT-Konflikte |

## Lizenz

Dieses Projekt ist unter der [MIT-Lizenz](LICENSE) lizenziert.
