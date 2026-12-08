# Kennzeichen-Monitor

Automatisierte Verfügbarkeitsprüfung für die in `config.json` hinterlegten Wunschkennzeichen.

## Status
Dieses Repository enthält zunächst die Konfigurations- und Workflow-Grundstruktur. Die konkrete Abfrage gegen das eKom21-Portal ist erst einsatzbereit, wenn der Portalablauf stabil und mit eindeutiger Ergebnis-Erkennung getestet wurde. Unklare Portalantworten dürfen niemals als „nicht verfügbar“ gewertet werden.

## E-Mail-Konfiguration
Für den Versand werden GitHub Actions Secrets benötigt:

- `SMTP_HOST`
- `SMTP_PORT` (z. B. 587)
- `SMTP_USER`
- `SMTP_PASS`
- `MAIL_TO` (Empfänger)

Empfänger: `oemersarisoy@gmx.de`

Bitte keine Zugangsdaten in Dateien, Issues oder Chatnachrichten eintragen.

## Sicherheitshinweis
Das Repository sollte auf **Private** gestellt werden. Keine Browser-Cookies, Session-Dateien oder Passwörter committen.
