# Kennzeichen-Monitor

Automatisierte Verfügbarkeitsprüfung für Wunschkennzeichen über das eKom21-Portal.

## Status
Die Grundstruktur ist angelegt. Die konkrete Abfrage muss zuerst mit eindeutigen Ergebnissen getestet werden. Unklare Portalantworten werden als Fehler/„unbekannt“ gewertet und niemals als „nicht verfügbar“.

## E-Mail-Konfiguration
Für den Mailversand werden GitHub Actions Secrets verwendet:

- `SMTP_HOST`
- `SMTP_PORT` (typisch 587)
- `SMTP_USER`
- `SMTP_PASS`
- `MAIL_TO`

Keine Zugangsdaten, Cookies oder Session-Dateien in das Repository committen.

## Sicherheit
Das Repository sollte auf **Private** gestellt werden, bevor weitere Konfigurationen hinterlegt werden.
