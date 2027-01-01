# Fin3000.com für Google Antigravity

**Fin3000.com – die AI-First-Buchhaltungslösung aus Deutschland.**

**Buchhaltung selber machen lassen.**

Für Selbstständige und Unternehmen jeder Größe.

Verbinde Google Antigravity per MCP mit Fin3000.com und gib deinem KI-Agenten einen Auftrag.

> Mach meine Buchhaltung für November. Zeig mir, welche Belege noch fehlen.

Dein KI-Agent ordnet Belege zu, gleicht Zahlungen ab und bucht nach DATEV
mit dem Kontenrahmen SKR03 oder SKR04. Er kann Rechnungen schreiben und
deine Umsatzsteuer-Voranmeldung für den ELSTER-Versand vorbereiten.
Du legst fest, was er tun darf. Die Meldung sendest du selbst in Fin3000.com ab.

Version 1.7.0 · [ZIP herunterladen](https://github.com/Fin3000/fin3000-antigravity/releases/latest/download/fin3000-antigravity.zip) · [Einrichtung](https://fin3000.com/hilfe/ki-assistent-mit-mcp-verbinden/) · [Berechtigungen](https://app.fin3000.com/features#mcp) · [Datenschutz](https://fin3000.com/datenschutz/)

## Einrichtung

Lade das verlinkte Paket herunter und entpacke es. Öffne das Terminal im Verzeichnis, in dem jetzt der Ordner `fin3000-antigravity` liegt. Prüfe vorab mit `agy plugin list`, ob das Plugin schon installiert ist. Entferne eine frühere manuelle Konfiguration derselben Adresse erst nach einer Sicherung.

```sh
agy plugin validate --strict ./fin3000-antigravity
agy plugin install ./fin3000-antigravity
```

Wähle die Verbindung in Antigravity. Der Server kann dort als `fin3000_fin3000` erscheinen. Für den ersten Login brauchst du eine Sitzung mit Browserzugang.

Zum Entfernen nutze `agy plugin uninstall fin3000`. Bewahre beim Update den bisherigen Ordner auf. Prüfe das neue Paket vor dem Austausch. Bei Problemen installiere die vorherige Fassung aus der Sicherung.

## Erste Abfrage

Prüfe die Adresse `https://api.fin3000.com/mcp`. Melde dich als Kontoinhaber über den Browser an. Gib keinen API-Schlüssel im Chat ein. Die Rechte für KI-Assistenten gelten für alle verbundenen Clients. Für diese Frage genügt Lesezugriff.

> Welche Kundenrechnungen sind heute bei meiner Firma Musterbüro überfällig? Zeige Rechnungsnummer, offenen Betrag und Stichtag. Berücksichtige alle Seiten. Ändere nichts.

Ersetze Musterbüro durch deinen Firmennamen. Vergleiche die Antwort mit den offenen Posten derselben Firma zum selben Stichtag. Auch null Treffer sind ein gültiges Ergebnis. Bei einem Anmeldefehler prüfe den aktivierten KI-Zugang und die Anmeldung als Kontoinhaber. Bei einer abgewiesenen Rücksprungadresse melde Client und Version an den [Support](https://fin3000.com/kontakt/). Sende keine Zugangsdaten.

Trenne beim Entfernen auch die zugehörige OAuth-Verbindung. Eine Änderung der gemeinsamen Rechte wirkt sich auf andere Assistenten aus.
