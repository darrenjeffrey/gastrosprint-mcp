# GastroSprint MCP

[English](README.md) · [Einrichtung öffnen](https://gastrosprint.de/preise/#abholung) · [Beispielkarte](examples/menu.md) · [Agent Skill](skills/gastrosprint-menu/SKILL.md)

Erstelle aus deiner Speisekarte einen privaten Entwurf für einen Bestellshop zur Abholung in Deutschland. Dein KI-Assistent liest die Karte und klärt offene Fragen. Du prüfst die Preise und entscheidest selbst, ob du den Shop für Bestellungen öffnest.

**Für die Bestellannahme und die Verbindung mit einem Bondrucker brauchst du die App GastroSprint Seller.** Den privaten Entwurf kannst du ohne App ausprobieren.

[App Store](https://apps.apple.com/de/app/gastrosprint-seller/id6840910642) · [Google Play](https://play.google.com/store/apps/details?id=de.gastrosprint.seller&hl=de&gl=DE)

[![Beispiel mit zwei Cappuccinogrößen und einer Haferdrink-Option](media/preview.png)](media/walkthrough.mp4)

[Vom Menü bis zur Bestellannahme mit GastroSprint Seller (Video auf Englisch)](media/walkthrough.mp4) mit einem fiktiven Café. Falls die Vorschau fehlt, lade die MP4-Datei herunter.

## Private Speisekarte außerhalb Deutschlands

Du kannst eine Karte für Österreich, Frankreich, Irland und Spanien (EUR), die Schweiz (CHF), das Vereinigte Königreich (GBP), die USA (USD), Kanada (CAD) und Australien (AUD) prüfen. Die Vorschau erkennt deine Browsersprache. Du kannst zwischen Deutsch, Englisch, Französisch und Spanisch wechseln. Deine Texte und Preise bleiben im Original.

> Mein Café ist in Zürich. Zeig mir eine Vorschau mit einem Cappuccino für 4,50 CHF und Haferdrink für 0,50 CHF Aufpreis. Frag mich vor der Übertragung.

Wer den Link hat, kann die Speisekarte **eine Stunde lang** ansehen. Bewahre ihn vertraulich auf und nutze zum erneuten Öffnen den ursprünglichen Link. Registrierung, Veröffentlichung, Bestellungen und Zahlungen sind in dieser Vorschau gesperrt.

## In drei Schritten zum deutschen Abholshop

1. Verbinde deinen Assistenten über die [Preisseite](https://gastrosprint.de/preise/#abholung) oder nutze die Serveradresse unten. Für den Entwurf brauchst du weder Konto noch API-Schlüssel.
2. Füge deine Karte als Text ein. Wenn dein Assistent PDFs oder Fotos lesen kann, kannst du auch eine Datei anhängen. Prüfe Gerichte, Größen, Extras und Preise. Erst mit deiner Zustimmung soll der Assistent die Daten übertragen.
3. Öffne den privaten Einrichtungslink innerhalb **einer Stunde**. Wer den Link hat, kann den Entwurf ansehen und übernehmen. Beende einen Probelauf vor der Registrierung.

> Ich betreibe das Café Morgenrot in Köln. Bereite einen privaten Abholshop vor. Ein kleiner Cappuccino kostet 3,20 €, ein großer 4,20 €. Haferdrink kostet bei beiden Größen 0,50 € extra. Ein Stück Apfelkuchen kostet 3,80 €. Zeig mir die Preise und frag vor der Übertragung nach.

Für einen Test ohne Übertragung fragst du „Was kosten ein großer Cappuccino mit Haferdrink und ein Stück Kuchen zusammen? Bitte keinen Entwurf anlegen.“ Das Ergebnis ist **8,50 €**.

## GastroSprint Seller im Restaurant einrichten

1. **Vor der Freigabe** installierst du GastroSprint Seller auf dem Gerät, mit dem dein Team Bestellungen annimmt. Gäste bestellen im Browser und bezahlen bei Abholung.
2. **Beim Shopstart** prüfst du im Browser Speisekarte, Betriebsangaben und Rechtstexte. Gib die Veröffentlichung und echte Bestellungen erst frei, wenn dein Team bereit ist. Bei einer neuen Selbstregistrierung geht der Shop mit der anschließenden E-Mail-Bestätigung online.
3. **Für den Bondruck** meldest du dich in der App mit deinem GastroSprint-Konto an und verbindest dein Gerät und den kompatiblen Bondrucker mit demselben lokalen Netzwerk. Öffne in der App **Einstellungen → Bondrucker**, wähle den Drucker und tippe auf **Testbon drucken**. Prüfe, ob der Bon am richtigen Drucker ankommt.
4. **Zur Bestellannahme** öffnest du die eingehende Bestellung in GastroSprint Seller. Prüfe Artikel und Abholzeit und nimm die Bestellung in der App an.

[Weitere Informationen zu Bestellannahme und Bondruck](https://gastrosprint.de/funktionen/)

## Assistent verbinden

```text
https://app.gastrosprint.de/api/mcp
```

Wähle Streamable HTTP und eine Verbindung ohne Anmeldung. Für Cursor und VS Code gibt es [Installationsbuttons](https://gastrosprint.de/preise/#abholung). Nach dem Download kannst du auch [clients/install.html](clients/install.html) lokal im Browser öffnen. Prüfe vor dem Bestätigen den Namen und die Adresse.

| Programm | Einrichtung |
| --- | --- |
| Claude im Browser oder am Desktop | Unter „Connectors“ einen eigenen Connector mit der Adresse oben hinzufügen. Die Organisation kann diese Möglichkeit einschränken. |
| Claude Code | [Vorlage für .mcp.json](clients/claude-code.json) |
| Codex | [Vorlage für ~/.codex/config.toml](clients/codex.toml) |
| Gemini CLI | [Vorlage für ~/.gemini/settings.json](clients/gemini-cli.json) |
| Cursor | [Vorlage für .cursor/mcp.json](clients/cursor.json) |
| Copilot CLI | [Vorlage für ~/.copilot/mcp-config.json](clients/copilot.json) |
| VS Code | [Editor-Vorlage für .vscode/mcp.json](clients/vscode.json) oder [Copilot-Vorlage](clients/copilot.json) bei Verwendung von mcpServers |
| ChatGPT | [Eigene Anleitung auf der Preisseite](https://gastrosprint.de/preise/#abholung). Die Verfügbarkeit hängt vom Arbeitsbereich ab. |

Ergänze nur den Eintrag für GastroSprint und behalte andere Server bei. Wähle pro Programm einen Weg. Alternativ findest du [Terminalbefehle und Herstelleranleitungen](README.md#connect) in der englischen Anleitung. Aktualisiere die Werkzeugliste nach dem Verbinden.

## Für KI-Agenten

Prüfe mit `tools/list`, ob `preview_international_menu` angeboten wird. Ergänze bei älteren Client-Konfigurationen die Liste der erlaubten Werkzeuge und verbinde GastroSprint erneut. Übermittle nach Zustimmung Land, Währung, Speisekarte und öffentliche Betriebsdaten. Nutze Hundertstel der bestätigten Währung, ein leeres Feld für eine unbekannte Region und eine leere Liste für Lieferzonen. Es findet keine Umrechnung statt.

Für Deutschland erwartet `prepare_restaurant_shop` strukturierte Angaben. Die [Beispieldaten](examples/arguments.json) zeigen den Aufbau. Größen haben einen vollständigen Preis, Extras einen Aufpreis. Alle Beträge stehen in Eurocent.

Kopiere bei Bedarf den Ordner [gastrosprint-menu](skills/gastrosprint-menu/SKILL.md) in ein vertrauenswürdiges Projekt. Codex und Gemini CLI nutzen `.agents/skills/`, Claude Code nutzt `.claude/skills/`. Die Serververbindung richtest du zusätzlich ein.

## Was wird gespeichert?

Dein Assistent liest die Originaldatei. Über diesen Zugang gehen nur die bestätigten Menüangaben und öffentlichen Betriebsdaten an GastroSprint. Der Entwurf verfällt nach einer Stunde. Die getrennte Nutzungsstatistik kann eine pseudonyme Kennung und Zeitpunkte im regulären Betrieb bis zu 90 Tage speichern. [Hinweise zum Datenschutz und zu vertraulichen Meldungen](SECURITY.md)

Das MCP-Werkzeug kann weder veröffentlichen noch Bestellungen annehmen, Drucker verbinden, Zahlungen auslösen oder bestehende Shops ändern.

[Preise und Einrichtung](https://gastrosprint.de/preise/#abholung) · [Hilfe](https://speisekarte.gastrosprint.de/support) · [AGB](https://gastrosprint.de/agb/)

Dieses Repository enthält Verbindungsdateien, Anleitungen und Beispiele. Der Quellcode des GastroSprint-Dienstes bleibt privat.
