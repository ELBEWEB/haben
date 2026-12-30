---
title: "Umzug aus Lexoffice / Lexware Office"
description: >-
  Von Lexware Office (Lexoffice) zu Haben wechseln: die drei Wege nach Tarif, Voraussetzungen, was bei offenen
  Posten anders ist und die Checkliste.
---

# Umzug aus Lexoffice / Lexware Office

Haben übernimmt deinen Bestand aus Lexware Office (früher Lexoffice), je nach Tarif auf einem von [drei Wegen](#drei-wege).

Den Ablauf, der für jeden Umzug gilt (Stichtag, offene Posten, Exporte, Abgleich je Jahr, Checkliste), beschreibt [Umzug nach Haben](umzug.md); hier steht, was bei Lexware Office anders ist. Unter **Einstellungen › Import** wählst du unter **Bisherige Buchhaltung** „Lexware Office“ und klickst **Import starten**.

> [!WARNING]
> Der Abruf über die API ist gegen die öffentliche Dokumentation von Lexware Office gebaut und mit nachgestellten Antworten getestet; ein Lauf gegen ein echtes Konto steht noch aus. Rechne beim ersten echten Abruf mit Fehlern und kündige erst, wenn der Abgleich für jedes Jahr aufgeht.

## Drei Wege

Buchungen, Bankumsätze und ELSTER-Protokolle liefert keiner der Wege; die legst du immer als [Exporte](umzug-exporte.md#schritt-4-exporte-ablegen) ab.

| | [Public API](lexoffice-api.md#schritt-1-und-2-über-die-public-api) | [Sicherung aus der Web-Oberfläche](lexoffice-sicherung.md#sicherung-aus-der-web-oberfläche) | [Nur über die Exporte](lexoffice-sicherung.md#nur-über-die-exporte) |
| --- | --- | --- | --- |
| Tarif | XL | jeder, auch S, M und L | jeder |
| So geht es | API-Schlüssel in Haben eintragen, **Alles abrufen** | Skript aus Haben in der Browser-Konsole von `app.lexware.de` starten, die ZIP-Dateien in Haben hochladen | DATEV-Buchungsstapel und Belegexport aus Lexware Office hochladen |
| Schritte | 1 bis 5 | 2 bis 5 | 4 und 5 |
| Kontakte | ✓ | ✓ | – |
| Artikel | ✓ | ✓ | per [CSV-Import](csv-import-artikel.md#artikel) |
| Rechnungen und Belege mit Positionen, Zahlungen und Steuerart | ✓ | ✓, Steuer je Position nachgerechnet | – |
| Original-PDF und E-Rechnungs-XML je Beleg | ✓ | ✓ | nur als ZIP im Archiv, ohne Suche nach Nummer |
| [Angebote, Auftragsbestätigungen und Lieferscheine](#angebote-auftragsbestätigungen-und-lieferscheine) | ✓ | ✓ | – |
| [Buchungen ohne Beleg](#buchungen-ohne-beleg) | – | ✓ | nur im DATEV-Stapel |
| Offene Posten übernehmen | ✓ | ✓ | von Hand anlegen |
| Umsatzsteuer je Monat im Abgleich | ✓ | ✓ | – (Summen je Jahr näherungsweise aus dem DATEV-Stapel) |
| Jahr im Abgleich „vollständig“ | ✓ | ✓ | nie |
| Wie verlässlich | dokumentierte Schnittstelle; gegen ein echtes Konto noch nicht gelaufen | nicht dokumentierte Adressen der Web-Oberfläche, Stand November 2026; ändert Lexware sie, kann das Skript scheitern | Standardformat (DATEV EXTF) |

Im Umzug fragt Haben zuerst, ob du die Public API hast, und zeigt dann die Schritte dieses Wegs; „Nein oder weiß ich nicht“ führt zur Sicherung aus der Web-Oberfläche.

Bei jedem Weg gilt: Anlagen trägst du mit dem Restbuchwert ein, einzeln oder als CSV-Liste ([Anlagen](anlagen.md#übernahme-aus-lexoffice), [CSV-Import](csv-import.md#anlagen)). Mahnungen übernimmt Haben nicht.

Bei jedem Weg gilt: Anlagen trägst du mit dem Restbuchwert ein, einzeln oder als CSV-Liste ([Anlagen](anlagen-uebernehmen.md#übernahme-aus-einer-anderen-buchhaltung), [CSV-Import](csv-import-anlagen.md#anlagen)). Angebote, Aufträge, Lieferscheine und Mahnungen übernimmt Haben nicht.

Unter **Archiv › Belege** öffnest du die PDFs und Bilder übernommener Belege in der [Seitenansicht](belege-pruefen.md#seitenansicht-im-archiv).

### Angebote, Auftragsbestätigungen und Lieferscheine

Sie liegen nach dem Umzug unter **Archiv › Auftragsdokumente** mit Status, Kontakt, Positionen, Bruttobetrag und PDF; ein Lieferschein hat keinen Betrag. Sie buchen nichts und zählen nicht zum Abgleich. Entwürfe bleiben draußen, auch Auftragsbestätigungen und Lieferscheine, die du in Lexware Office nie abgeschlossen hast.

Ein neuer Abruf oder eine neue Sicherung legt nichts doppelt an und versucht ein fehlendes PDF noch einmal; sonst reichst du es auf der Detailseite nach. Hat sich das Dokument seit der Archivierung in Lexware Office geändert, hängt Haben das PDF nicht an und nennt es bei den offenen Punkten; nur der Status darf weiter sein. Ziehst du erst über die Public API und dann mit der Sicherung um oder umgekehrt, vergleicht Haben, was beide Wege nennen: Nummer, Datum, Titel, Texte, Anschrift, Positionen und Summen.

- **Public API:** Ein API-Schlüssel aus der Zeit, bevor Lexware Office Angebote über die API anbot, darf sie nicht lesen. Der Abruf läuft dann durch, archiviert Auftragsbestätigungen und Lieferscheine und nennt die Angebote bei den offenen Punkten; mit einem neuen Schlüssel holt der nächste Abruf sie nach.
- **Sicherung aus der Web-Oberfläche:** Eine Sicherung, die ein Skript aus Haben bis Version 0.19.1 erstellt hat, enthält sie nicht. Kopiere das Skript neu und lass es noch einmal laufen.

Schreibst du die Rechnung zu einem Angebot in Haben, trag die Angebotsnummer als **Eigene Auftragsnummer** ein ([Bestellnummer, Auftrag und Lieferschein](rechnungen.md#bestellnummer-auftrag-und-lieferschein)).

## Voraussetzungen

- Für die Public API brauchst du den **Tarif XL**. Den API-Schlüssel erzeugst du in Lexware Office unter **Erweiterungen › Public API** (`app.lexware.de/addons/public-api`).
- Die Versteuerungsart in Haben sollte dieselbe sein wie in Lexware Office ([Voraussetzungen](umzug-planen.md#voraussetzungen)).
- Für die Public API braucht der Server Zugriff auf `https://api.lexware.io`.

## Wobei brauchst du Hilfe?

Ein Skript läuft in deinem angemeldeten Lexware Office, liest Kontakte, Artikel, Rechnungen, Gutschriften und Belege mit Zahlungen, Original-PDF und E-Rechnungs-XML, die [Angebote, Auftragsbestätigungen und Lieferscheine](#angebote-auftragsbestätigungen-und-lieferscheine) sowie die [Buchungen ohne Beleg](#buchungen-ohne-beleg) und lädt sie als ZIP-Dateien herunter. Haben übernimmt diese Sicherung wie einen Abruf über die API; Schritt 2 bis 5 laufen danach unverändert. Was für Skripte im Browser gilt und warum wir sie für zulässig halten, steht unter [Skripte im Browser](umzug.md#skripte-im-browser).

- :material-rocket-launch-outline: **[Public API](lexoffice-api.md)**

    Schritt 1 und 2 im Tarif XL.

- :material-code-tags: **[Ohne Public API](lexoffice-sicherung.md)**

Schritt 2 nennt unter „Die Sicherung lässt … aus“, wie viele Entwürfe und sonstige Vorgänge das Skript ausgelassen hat. Belege, die es nicht laden konnte, stehen unter den offenen Punkten beim Abruf. Lässt du das Skript später noch einmal laufen und lädst die neue Sicherung hoch, überspringt Haben, was schon da ist, und holt fehlende Belege und Dateien nach.

- :material-chart-box-outline: **[Abgleich](lexoffice-abgleich.md)**

    Steuerarten, GmbH und UG, §13b.

In Lexware Office kannst du einen Bankumsatz direkt einer Kategorie zuordnen, ohne Beleg, etwa Kontoführungsgebühren, Privatentnahmen oder eine Zahlung, deren Rechnung fehlt. Solche Buchungen gehen mit ihrer Vorsteuer in die Voranmeldung ein, stehen aber nicht in der Belegliste, und die Public API liefert sie nicht. Fehlen sie, weicht die Umsatzsteuer je Monat in Haben von der übermittelten Voranmeldung ab. Das Skript findet sie über die Bankumsätze, nicht im Kassenbuch. Haben übernimmt sie so:

- Als Einnahme- bzw. Ausgabebeleg ohne Nummer und ohne Datei, mit dem Namen aus dem Bankumsatz als Kontakt und dem Verwendungszweck in der Notiz „Buchung ohne Beleg“. Bezahlt ist er am Buchungstag des Bankumsatzes.
- Eine Ausgabe bestätigst du in der Belegansicht mit **Buchung ohne Beleg bestätigen** ([Dateistand](umzug.md#dateistand)). Die Bestätigung ersetzt keinen Eigenbeleg; für den Vorsteuerabzug braucht es die Rechnung.
- Die Steuer rechnet Haben aus Betrag und Satz wie Lexware Office aus dem Bruttobetrag heraus (250,00 € zu 19 % → 39,92 €), außer bei [§ 13b und innergemeinschaftlichem Erwerb](#eingangsbelege-nach-13b).
- **Privat und Geldtransit:** Buchungen, deren Kategorien alle „privat“, „Geldtransit“, „Einkommensteuer“, „Kirchensteuer“ oder „Solidaritätszuschlag“ im Namen tragen, sind archiviert, zählen aber weder in Einnahmen und Ausgaben noch in der Umsatzsteuer; der Abgleich weist sie getrennt aus. Bei GmbH und UG gilt die [Einordnung bei GmbH und UG](#einordnung-bei-gmbh-und-ug).

Hast du per API umgezogen, fehlen diese Buchungen. Entferne dann den API-Schlüssel mit **Schlüssel entfernen**, damit Haben den Kasten für die Sicherung zeigt, lass das Skript laufen und lade die Sicherung hoch: Haben überspringt, was schon da ist, und übernimmt, was fehlt, etwa die Buchungen ohne Beleg.

### Nur über die Exporte

Ohne Skript und ohne API:

1. In Lexware Office unter **Einstellungen › Export** je Geschäftsjahr die DATEV-konformen Dateien exportieren und den Buchungsstapel (`EXTF_Buchungsstapel_….csv`) als **DATEV-Buchungsstapel** ablegen.
2. Den IDEA-Export, die ELSTER-Protokolle und die Kontoauszüge ablegen ([Schritt 4](umzug.md#schritt-4-exporte-ablegen)).
3. Die Belegdateien sichern: Der DATEV-Export „ohne Belegbilder“ enthält keine PDFs. Laut Lexware-Hilfe gibt es unter **Einstellungen › Export** auch einen Belegexport als ZIP mit je einem PDF und XML pro Beleg; ob dein Tarif ihn anbietet, siehst du dort. Lege die ZIP je Jahr als **Sonstiges** ab.
4. Kontakte mit dem Kontakt-Export von Lexware Office per [CSV-Import](csv-import.md#kontakte) anlegen, offene Posten von Hand.

Die Prüfungen „Belege und Rechnungen per API abgerufen“ und „Jeder Beleg hat eine Datei“ bleiben dann offen; ob alles da ist, entscheidest du selbst.

## Schritt 1 und 2 über die Public API

<a id="schritt-1-verbindung-zu-lexware-office"></a><a id="schritt-2-kontakte-rechnungen-und-belege-abrufen"></a><a id="kontakte-verknüpfen"></a><a id="rate-limit-abbruch-und-fortsetzen"></a>

Füge den API-Schlüssel ein und klicke **Prüfen und speichern**; klappt das, steht der Firmenname aus Lexware Office da. Nach dem Umzug löschst du ihn mit **Schlüssel entfernen** und widerrufst ihn in Lexware Office. **Alles abrufen** holt dann:

1. **Kontakte** mit Rolle (ohne Rolle als Kunde), Kunden- und Lieferantennummer, Rechnungsadresse, erster E-Mail-Adresse und USt-IdNr.; weitere Lieferadressen als [Lieferanschriften](kontakte.md#lieferanschriften). Archivierte Kontakte kommen archiviert an. Einen gleichnamigen Kontakt verknüpft Haben, ohne Lieferadressen dazuzunehmen.
2. **Artikel** in den Artikelkatalog, archivierte archiviert. Einen Artikel mit gleicher Artikelnummer (ohne Nummer: gleicher Bezeichnung) verknüpft Haben, statt ihn zu ändern. Artikel mit unbekannter [Einheit](csv-import.md#artikel) oder anderem Steuersatz als 19, 7 und 0 % stehen bei den offenen Punkten.
3. **Belegliste:** Ausgangsrechnungen, Gutschriften und Abschlagsrechnungen aus dem Rechnungsmodul sowie Einnahme- und Ausgabebelege samt Gutschriften aus der Buchhaltung, archiviert und nicht archiviert.
4. **Belege und Dateien:** Details, Zahlungen, Original-PDF, bei E-Rechnungen das XML und bei Buchhaltungsbelegen alle Anhänge, dazu die Namen der Kategorien.
5. **[Angebote, Auftragsbestätigungen und Lieferscheine](#angebote-auftragsbestätigungen-und-lieferscheine)** samt PDF ins Archiv.

Bei Schlussrechnungen rechnet Haben die verrechneten Abschläge je Steuersatz heraus; die Abschlagsrechnungen sind eigene Belege und zählen nicht doppelt. Bei ungeprüften Belegen ohne Belegdatum nimmt Haben das Anlagedatum.

### Was die API nicht liefert

- **Keine Buchungen** (Kontierung, Umbuchungen, Salden): nur im DATEV-Export.
- **Keine Bankumsätze:** Kontoauszüge holst du bei der Bank.
- **Keine [Buchungen ohne Beleg](#buchungen-ohne-beleg):** nur über das Skript.
- **Keine übermittelten Voranmeldungen** und keine ELSTER-Protokolle.
- **Kein Anlagenverzeichnis:** Anlagen trägst du unter **Anlagen › Anlage übernehmen** ein ([Anlagen und AfA](anlagen.md#übernahme-aus-lexoffice)).

## Schritt 3 bis 5

Offene Posten, Exporte und Abgleich je Jahr stehen unter [Umzug nach Haben](umzug.md): [Stichtag](umzug-offene-posten.md#stichtag), [offene Posten](umzug-offene-posten.md#schritt-3-offene-posten-übernehmen), [DATEV-Buchungsstapel](umzug-exporte.md#datev-buchungsstapel), [Abgleich je Jahr](umzug-abgleich.md#schritt-5-abgleich-je-jahr), [Eröffnung aus dem DATEV-Stapel (GmbH und UG)](umzug-gmbh.md#eröffnung-aus-dem-datev-stapel-gmbh-und-ug) und [Vor der Kündigung](umzug.md#vor-der-kündigung). Bei Lexware Office kommt dazu:

- **Zahllast der Voranmeldung:** Lexware Office führt sie als Ausgabebeleg des Finanzamts mit einer Nummer wie „UStVA-2026-10“. Haben erkennt sie daran oder am Finanzamt als Kontakt mit Umsatzsteuer in Kategorie oder Nummer und übernimmt sie nicht als Beleg ([Schritt 3](umzug-offene-posten.md#schritt-3-offene-posten-übernehmen)).
- **Kategorie** eines übernommenen Ausgabebelegs leitet Haben je Position grob aus dem Kategorienamen ab.
- **Privates, Darlehen, Gewerbesteuer, Einkommensteuer und Anlagegüter** erkennt Haben am Namen der Kategorie und übernimmt solche Belege nicht, Anlagegüter nur bei EÜR ([Gründe](umzug-offene-posten.md#was-nicht-übernommen-wird)).
- **Exporte:** den IDEA-Export für die Betriebsprüfung und den DATEV-Export findest du unter **Einstellungen › Export**.

## Vor der Kündigung

Zur [gemeinsamen Checkliste](umzug.md#vor-der-kündigung):

- [ ] Bei Umzug per API: Buchungen ohne Beleg mit dem Skript nachgeholt
- [ ] Angebote, Auftragsbestätigungen und Lieferscheine im Archiv, fehlende PDFs nachgereicht
- [ ] API-Schlüssel in Haben entfernt und in Lexware Office widerrufen
