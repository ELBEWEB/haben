---
title: "KI-Assistenten per MCP: Buchhaltung im Gespräch abfragen"
description: >-
  Haben per MCP mit Claude oder einem lokalen Modell verbinden: was der Zugang darf, was an den Anbieter geht
  und wie du ihn einrichtest.
---

# KI-Assistenten (MCP)

Haben lässt sich im Gespräch mit einem KI-Assistenten abfragen, etwa mit Claude Code, Claude Desktop oder einem lokalen Modell: „Welche Rechnungen sind überfällig?“, „Wie viel Umsatzsteuer zahle ich im Oktober?“, „Was fehlt noch für die Jahreserklärung 2025?“, „Welche Kunden kaufen nicht mehr?“.

Der Assistent arbeitet dabei über Werkzeuge, die Haben nach dem [Model Context Protocol (MCP)](https://modelcontextprotocol.io) anbietet.

Ab Werk kann der Zugang **nur lesen**. Mit dem Recht `haben:entwuerfe` legt der Assistent auch [Entwürfe für Rechnungen und Angebote](ki-assistenten-aufgaben.md#entwürfe-für-rechnungen-und-angebote) an, mit `haben:bankabruf` holt er [neue Bankumsätze](ki-assistenten-aufgaben.md#bankabgleich-im-gespräch).

Buchen, Festschreiben, Stornieren, Löschen, Mails versenden und alles, was an ELSTER geht, machst du immer selbst in Haben. Die Antworten der Werkzeuge enthalten dafür Links auf die passende Seite.

## Datenschutz

Was der Assistent über die Werkzeuge liest, geht an den Anbieter des Modells.

Bei Claude sind das die Server von Anthropic, **auch wenn Haben nur im Heimnetz läuft und der Client auf deinem Rechner**: Lokal heißt nur, dass Haben selbst nicht aus dem Internet erreichbar sein muss.

Ganz lokal bleibt es nur mit einem lokalen Modell (etwa LM Studio oder Open WebUI mit Ollama).

- Der Zugang ist standardmäßig aus und wird ausdrücklich eingeschaltet.
- Kein Werkzeug gibt ELSTER-Zertifikat, PIN, Passwörter, API-Schlüssel oder die Steuer-ID heraus.
- `kontakte` gibt Name und Anschrift deiner Kunden und Lieferanten heraus, auch von Privatpersonen. E-Mail, Telefon, IBAN und Ansprechpartner liefert es nicht.
- `kunden` nennt deine Kunden mit Namen, auch Privatpersonen, dazu je Kunde Umsatz mit Anteil und Vorjahr, Zahl der Rechnungen, Status, letzte Rechnung, Zahlungsdauer, Mahnungen, ausgebuchte Beträge und den Link zum Kontakt.
- `lohn`, `sv_meldungen`, `fristen` und `uebersicht` nennen deine Mitarbeiter mit Namen:
    - `lohn` gibt je Mitarbeiter Name, Personalnummer und den Stand der Abrechnung heraus, `sv_meldungen`, `fristen` und `uebersicht` im Titel einer Meldung zur Sozialversicherung den Namen und Beginn oder Ende der Beschäftigung.
    - Beträge je Mitarbeiter, Steuer-ID, Versicherungsnummer, Geburtsdatum, Anschrift, IBAN, Krankenkasse, Steuerklasse, Kirchensteuermerkmal und Kinder geben `lohn` und `sv_meldungen` nicht heraus.
    - Beträge nennt `lohn` nur als Summen der Firma. Daraus lässt sich trotzdem der Betrag einer Person ablesen, etwa wenn nur sie Lohnsteuer zahlt (Geschäftsführer neben Minijobs), wenn nur ihr Lohn noch offen ist oder wenn sie dazukommt oder geht.
- `fristen` nennt bei Vertragsfristen den Namen des Vertrags und den Lieferanten oder Kunden, auch Privatpersonen.
- `liquiditaet` gibt den Text deiner [Planposten](liquiditaet-planposten.md#planposten) heraus, auch der privaten.
- `artikel` gibt die interne Notiz eines Artikels und Kundenrabatte nicht heraus.
- `beleg` nennt bei einer Bewirtung Anlass, Ort, Tag und die Zahl der Einträge unter Teilnehmer, nicht die Namen. Anlass und Ort gehen so an den Assistenten, wie du sie eingetragen hast.

## Wobei brauchst du Hilfe?

<div class="grid cards" markdown>

- :material-rocket-launch-outline: **[Einrichten](ki-assistenten-einrichten.md)**

    Claude Code, Desktop, claude.ai, Handy.

- :material-shield-check-outline: **[Fremde Texte](ki-assistenten-sicherheit.md)**

    Schutz vor Prompt-Injection.

- :material-book-open-variant: **[Werkzeuge](ki-assistenten-werkzeuge.md)**

    Was der Assistent lesen kann.

- :material-file-document-edit-outline: **[Entwürfe und Bankabgleich](ki-assistenten-aufgaben.md)**

    Auch Voranmeldungen aus Lexware Office.

1. In Haben den Zugang für KI-Assistenten einschalten (siehe oben). Solange er aus ist, gibt es den OAuth-Weg nicht: Alle seine Adressen antworten mit 404.
2. In claude.ai unter **Einstellungen › Connectors › Benutzerdefinierten Connector hinzufügen** einen Namen und die Adresse `https://haben.example.de/api/mcp` eintragen. Client-ID und Secret bleiben leer.
3. **Verbinden** öffnet Haben. Haben zeigt, wohin es danach zurückgeht und wie sich der Assistent nennt; den Namen wählt er selbst. **Zulassen** schließt die Einrichtung ab.

Zulassen geht nur innerhalb von fünf Minuten nach der Anmeldung. Ist deine Sitzung älter, meldest du dich mit **Erneut anmelden** neu an und kommst zurück. Im [SSO-Modus](installation-sso.md) entscheidet der Anbieter, ob er bei der neuen Anmeldung wieder nach dem Passwort fragt.

Die Verbindung steht danach unter **API-Tokens** wie ein Token, mit dem Namen des Clients und „OAuth-Verbindung“, und lässt sich dort widerrufen. Sie hat nur `haben:lesen`. Wird die Verbindung 30 Tage nicht genutzt, endet sie, und du verbindest erneut. Wer den Zugang ausschaltet, sperrt auch die Verbindungen.

### Claude-App auf dem Handy über deinen Rechner

Läuft das Gespräch in einer Session von Claude Desktop oder Claude Code auf deinem Rechner, kannst du es mit [Remote Control](https://code.claude.com/docs/en/remote-control) in der Handy-App weiterführen; Claude Desktop lädt Haben aus `claude_desktop_config.json` auch in diese Sessions. Den Aufruf an Haben macht dabei dein Rechner, Haben muss also nicht aus dem Internet erreichbar sein.

### Andere Clients

Jeder MCP-Client, der Streamable HTTP mit eigenem Header spricht, funktioniert: Adresse `https://<deine Adresse>/api/mcp`, Header `Authorization: Bearer <Token>`. Der Endpunkt ist zustandslos und nimmt nur POST an.

Agenten wie Hermes Agent oder OpenClaw laufen auf deinem Rechner oder im Heimnetz und können Haben nach Zeitplan abfragen, etwa täglich offene Posten und Fristen.

### Haben im Heimnetz mit eigenem Zertifikat

Caddy signiert Zertifikate für lokale Namen wie `haben.lan` mit seiner eigenen CA. Node-Clients wie Claude Code und `mcp-remote` vertrauen ihr nur, wenn du sie angibst, etwa mit `NODE_EXTRA_CA_CERTS=/pfad/zu/caddy-root.crt` (das Root-Zertifikat liegt im Caddy-Datenverzeichnis unter `pki/authorities/local/root.crt`). Die Alternative ist eine echte Domain mit DNS-Challenge, die nur intern auflöst.

## Werkzeuge

| Werkzeug | Liefert |
| --- | --- |
| `uebersicht` | aktuelle Voranmeldung mit Zahllast und Fälligkeit, offene und überfällige Rechnungen, Umsatz netto im Monat und im Vormonat (Erlöskonten nach Buchungsdatum wie die Übersicht), Belege zu prüfen, Bankumsätze ohne Zuordnung, ausstehende AfA, Einspruchsfristen, ELSTER-Zertifikat, nächste Fristen |
| `fristen` | offene Steuerfristen, auf Wunsch auch Erledigtes der letzten 60 Tage |
| `offene_posten` | offene Forderungen und Verbindlichkeiten mit Summen und Tagen über Fälligkeit |
| `liquiditaet` | [Liquiditätsvorschau](liquiditaet.md) wie auf der Seite, mit Tiefpunkt, Warnung vor dem Mindestbestand und Posten samt Link zur Quelle; `skonto` nimmt Verbindlichkeiten zum Skonto-Termin |
| `ueberfaellige_rechnungen` | überfällige Rechnungen mit letzter Mahnstufe |
| `rechnungen` | Ausgangsrechnungen, filterbar nach Status, Jahr und Kunde oder Rechnungsnummer |
| `lieferscheine` | festgeschriebene [Lieferscheine](angebote.md#lieferscheine), filterbar nach Jahr und Nummer, Kunde, Auftragsbestätigung oder Rechnung |
| `lieferschein` | ein Lieferschein mit Positionen und Mengen, im Entwurf zu einer Auftragsbestätigung mit bestellter und gelieferter Menge und dem Hinweis bei Übermenge |
| `belege` | Belege zu prüfen, gebucht oder alle |
| `beleg` | ein Beleg mit Positionen, Beträgen je Steuersatz, Privatanteil, Vorsteueranteil und den offenen Punkten vor dem Buchen |
| `konten` | der Kontenrahmen mit den Konten, die Haben kennt, den [Belegkategorien](buchhaltung.md#aufwandskonten-der-belegkategorien) mit ihrem Konto und den [eigenen Konten](buchhaltung.md#eigene-konten) |
| `bankumsaetze_ohne_zuordnung` | Bankumsätze ohne Zuordnung je Konto |
| `umsatzsteuer_voranmeldung` | Kennzahlen eines Monats oder Quartals mit Vorprüfung und Abgleich mit dem Journal |
| `ustva_ausfuellliste` | Werte der Voranmeldung zum Eintragen in Mein ELSTER, in der Reihenfolge des Formulars, siehe [Mein ELSTER mit KI-Assistent](elster-mit-assistent.md) |
| `ustid_bestaetigungen` | letzte [Antwort des BZSt](kontakte.md#ust-idnr-beim-bzst-bestätigen) je USt-IdNr. oder die Nummern der nächsten Zusammenfassenden Meldung ohne frische gültige Antwort; fragt nie selbst beim BZSt |
| `kontakte` | [Kontakte](kontakte.md) nach Name, Kunden- oder Lieferantennummer oder USt-IdNr., ohne archivierte: Name, Nummern, Anschrift, USt-IdNr. und ob Kunde oder Lieferant |
| `bwa` | [BWA](bwa.md) eines Monats, Quartals oder Jahres mit den Zahlen der Seite: Form (43 oder 01), Zeilen, Kennzahlen, kumulierte Werte und Unvollständiges; `vergleich` nimmt `vorjahr` (Standard), `vorperiode` oder `keiner`, `zeile` zerlegt bei Form 43 die Abweichung einer Zeile wie „Warum?“ auf der Seite |
| `lohn` | [Lohnabrechnung](lohn.md) eines Monats: Stand je Mitarbeiter ohne Beträge, für die ganze Firma die [Lohnsteuer-Anmeldung](lohn.md#lohnsteuer-anmeldung) mit Frist, Stand und Gesamtbetrag und die Summe der offenen Lohnverbindlichkeiten von heute; eine Abgabe in Mein ELSTER kennt Haben nicht |
| `sv_meldungen` | [Beitragsnachweise und Meldungen](lohn.md#sv-meldeportal) für Minijobs eines Monats oder Jahres mit Frist und dem Vermerk „im Portal abgegeben“, ohne Beträge und Formularfelder |
| `euer` | Einnahmen-Überschuss-Rechnung eines Jahres mit Monatswerten; mit `betrieb` (Name oder id, bei eingeschalteten [Betrieben](buchhaltung.md#mehrere-betriebe)) die Zeilen dieses Betriebs ohne Monatswerte und, was ohne Zuordnung beim ersten Betrieb steht |
| `jahreserklaerung` | Stand von Umsatzsteuererklärung und Anlage EÜR mit Hinweisen, im Einzelunternehmen der Gewinn für die Einkommensteuer, mit mehreren Betrieben je Betrieb |
| `archiv_auftragsdokumente` | aus sevDesk, FastBill, MOCO, Lexware Office oder lokalen Paketen archivierte Angebote, Auftragsbestätigungen und Lieferscheine eines Jahres, filterbar nach Art und Nummer oder Kontakt, siehe [Umzug aus sevDesk](sevdesk.md#angebote-auftragsbestätigungen-und-lieferscheine), [Umzug aus FastBill](fastbill.md#angebote), [Umzug aus MOCO](moco.md) und [Umzug aus Lexware Office](lexoffice.md#angebote-auftragsbestätigungen-und-lieferscheine) |
| `archiv_auftragsdokument` | ein archiviertes Auftragsdokument mit Positionen und Dateien |
| `lexoffice_abgleich` | Umzug aus Lexware Office: Verbindung, letzter Abruf mit fehlgeschlagenen Belegen, je Jahr die Prüfungen, Summen, Steuerarten und die nachgerechnete Umsatzsteuer je Monat |
| `lexoffice_belege` | abgerufene Lexoffice-Belege eines Jahres oder Monats mit Beträgen je Steuersatz, Steuerart und Zahlungen |
| `lexoffice_beleg` | ein Lexoffice-Beleg mit allen Feldern, Dateien und der gespeicherten Antwort der API (ohne Steuernummern) |
| `lexoffice_konten` | Soll, Haben und Saldo je Konto aus dem archivierten DATEV-Buchungsstapel für ein Jahr oder einen Monat, mit Summen der Erträge und Aufwendungen |
| `lexoffice_buchungen` | einzelne DATEV-Buchungen eines Jahres oder Monats, filterbar nach Konto oder nach Buchungen ohne passenden Beleg |

Listen kommen in Seiten: `offene_posten`, `liquiditaet` (die Posten), `rechnungen`, `lieferscheine`, `belege`, `bankumsaetze_ohne_zuordnung`, `kontakte`, `lohn` (die Mitarbeiter), `sv_meldungen`, `archiv_auftragsdokumente`, `lexoffice_belege` und `lexoffice_buchungen` nehmen `limit` (Standard 50, höchstens 200) und `offset` wie die [REST-API](api.md) und nennen mit `total` die Zahl aller Treffer.

### Voranmeldungen aus Lexware Office vergleichen

Die `lexoffice_`-Werkzeuge helfen beim [Umzug aus Lexoffice](lexoffice.md). Was der Assistent damit prüfen kann:

- **Vollständigkeit:** `lexoffice_abgleich` zeigt je Jahr, welche Prüfungen offen sind (fehlender DATEV-Stapel, ELSTER-Protokolle, Kontoauszüge, Belege ohne Datei), welche Dateien abgelegt sind und welche Belege der Abruf nicht lesen konnte.
- **Voranmeldungen:** Gib dem Assistenten die Zahlen einer in Lexware Office abgegebenen Voranmeldung, etwa „Vergleich die Voranmeldung März 2025 aus Lexoffice mit dem Altbestand in Haben: Kz 81 12.345, Kz 66 1.234“. Er nimmt die nachgerechneten Monatswerte aus `lexoffice_abgleich` und geht bei einer Abweichung mit `lexoffice_belege` und `lexoffice_beleg` bis auf den einzelnen Beleg zurück. Was weder Einnahme noch Ausgabe ist ([Einordnung](lexoffice.md#einordnung-bei-gmbh-und-ug)), steht summiert unter `nichtEinnahmeOderAusgabe`.
- **Konten und EÜR:** Die Lexware-API liefert keine Buchungen. Die stehen im DATEV-Buchungsstapel, den du im Archiv ablegst. `lexoffice_konten` rechnet daraus Salden je Konto und Monat oder Jahr, `lexoffice_buchungen` zeigt die einzelnen Buchungen eines Kontos. Leg Saldenliste oder EÜR aus Lexware Office daneben (Zahlen ins Gespräch kopieren), dann vergleicht der Assistent Konto für Konto.

Den Abruf selbst und das Hochladen der Exporte machst du in Haben. PDFs im Archiv kann der Assistent nicht lesen.

Beträge kommen in Euro, Datumsangaben als JJJJ-MM-TT.

## Die Doku für Assistenten

Damit ein Assistent Fragen zur Bedienung aus dieser Doku beantwortet: In `llms.txt` direkt unter der Adresse dieser Doku stehen alle Seiten mit einer kurzen Beschreibung. Jede Seite gibt es auch als Markdown, mit `.md` statt `.html` in der Adresse.

## Protokoll und Grenzen

Unter **Letzte Aufrufe** steht, welcher Assistent wann welches Werkzeug benutzt hat und ob es geklappt hat, ohne Eingaben und Ergebnisse. Haben hebt das 90 Tage auf.

Ein Bankabruf steht außerdem im [Abrufprotokoll](bank-konten.md#verbindungen), dort als „Von Hand“. Je Token sind 120 Anfragen pro Minute erlaubt, zusammen mit Aufrufen der REST-API; schickt ein Client mehrere Nachrichten in einer Anfrage (Batch), zählt jede einzeln.

Was ein Assistent anlegt oder ändert, steht im Änderungsprotokoll mit seinem Token als Akteur (`api:<Token-ID>:<Name>`).

Dort stehen auch das Ein- und Ausschalten des Zugangs und wer ein Token angelegt, übernommen, widerrufen oder deaktiviert oder einen Connector verbunden hat. Das Token selbst und sein Hash sind Zugangsdaten wie die Passkeys und stehen nicht darin.

Jedes Token hat einen verantwortlichen Inhaber; wird er [gesperrt oder entfernt](steuerberatung.md#sperren-und-entfernen) oder verliert er im SSO-Modus die Inhaberrolle, deaktiviert Haben seine Tokens, siehe [Tokens nach Gruppenentzug](installation-sso.md#tokens-nach-gruppenentzug).
