# Hinweise für Claude

## Überblick

Domain `bestellliste`, Karte `custom:bestellliste-card`, Sensor `sensor.bestellliste_abgleich`.

- Alle Bestellungen aus dem Postfach mit Summen nach Warengruppe, Person, Jahr und Shop, dazu Suche, Filter, Korrekturen.
- Den Abgleich macht eine geplante Claude-Aufgabe (`docs/abgleich-vorlage.md`); der Knopf ⟳ startet sie sofort.
- Abgleich mit den Buchungen aus peBs Kontoauszüge in der Karte.
- Liefert die Liste an peBs Kontoauszüge (Dienst `bestellungen`, ab 1.12.0): Dort wird die Warengruppe zur Kategorie
  der Amazon-Buchung.

**Wichtig:** Die Bestellungen speichert nicht die Integration. Die Liste steht in der Kartenkonfiguration eines Dashboards,
Korrekturen und Einstellungen in einem zweiten Dashboard als Datenspeicher.

## Thema → Datei

Zuerst hier nachsehen und nur die genannten Dateien öffnen. Pfade unter `custom_components/bestellliste/`; „Karte“ =
`frontend/bestellliste-card.js`. „Einstieg“ sind Klassen und Funktionen
zum Suchen mit `grep`. Kommt eine Funktion dazu oder zieht sie um, Überblick und Tabelle mitpflegen.

| Thema | Dateien | Einstieg |
| --- | --- | --- |
| Abgleich starten, Status, Grenzen je Stunde/Tag | `kern.py`, `logik.py` | `_abgleich_starten`, `_routine_feuern`, `bremse`, `sensor_daten` |
| Rückmeldung der Claude-Aufgabe | `kern.py` | `_lauf_fertig` |
| Start-Schlüssel | `kern.py`, `logik.py`, `speicher.py` | `_schluessel_setzen`, `token_sauber`, `entschluesseln`, `json_schreiben` |
| Liste für andere Integrationen lesen (Dienst `bestellungen`, nutzt peBs Kontoauszüge) | `kern.py`, `logik.py` | `_bestellungen`, `karten_finden`, `zeilen_wirksam`, `zeilen_filtern` |
| Weitere Amazon-Konten | `docs/abgleich-vorlage.md` | `<AMAZON_KONTEN>` |
| peBs-Verbund | `kern.py`, `logik.py` | `_verbund_suchen`, `verbund_suchen` |
| Sensor | `sensor.py` | `AbgleichSensor` |
| Regeln der Claude-Aufgabe, Datenformat | `docs/abgleich-vorlage.md` |  |
| Karte: Übersicht, Diagramm, Liste | Karte | `_overviewHtml`, `_pieHtml`, `_listHtml`, `_orderHtml` |
| Karte: Filter und Summen | Karte | `_renderFilters`, `matches`, `aggregate` |
| Karte: Bearbeiten und Speichern | Karte | `_editorHtml`, `_saveChanges`, `_mutateStore` |
| Karte: Abgleich mit dem Konto | Karte | `_kontoAbgleich`, `_kontoZeile` |
| Karte: Warengruppen, Personen | Karte | `WARENGRUPPEN`, `DEFAULT_PERSONS` |
| ✕ zum Leeren in Eingabe- und Suchfeldern (gemeinsamer Baustein) | Karte | `PebsLeeren`, `PebsLeeren.anbinden` |

Ändert sich das Datenformat, Karte, `logik.py` (`zeilen_wirksam`) und `docs/abgleich-vorlage.md` zusammen anpassen.

## Versionsnummern und Releases

- Umbenannt am 28.12.2026: Das Repo hieß bis dahin `peBs-ha_orderlist`. GitHub leitet alte Adressen weiter; der Marketplace
  behält in Home Assistant Ordner, Domain und Karten-Adresse unverändert – dort heißt also nichts neu.
- Jede Änderung an `custom_components/` bekommt eine neue Versionsnummer `x.y.z`: Fehlerbehebung → z, neue Funktion → y, große Umstellung → x.
- Die Nummer steht an diesen Stellen und muss überall gleich sein:
  - `custom_components/bestellliste/manifest.json` („version“)
  - `custom_components/bestellliste/const.py` (`VERSION`)
  - `custom_components/bestellliste/frontend/bestellliste-card.js` (`VERSION`)
- Nach dem Push auf `main` legt die Action „Release“ (`.github/workflows/release.yml`) Tag und GitHub-Release mit dieser Nummer an (ohne „v“, z. B. `1.4.0`). Die Commit-Texte seit dem letzten Release werden zu den Release-Notes, die Home Assistant im Update-Dialog zeigt – deshalb als Betreff „x.y.z: Was ist neu“ und darunter kurz auf Deutsch, was sich ändert.
- Ohne neue Nummer gibt es kein Release, und der Marketplace in Home Assistant bietet kein Update an; die Action schlägt dann fehl. Tags und Releases nicht von Hand anlegen oder verschieben.
- In Home Assistant installieren: warten, bis GitHub das Release in der Liste zeigt (`gh api repos/bryce2071/peBs-ha_bestellungen-importer/releases --jq '.[0].tag_name'` ergibt `x.y.z`; das dauert manchmal einige Minuten, vorher sieht es der Marketplace nicht), dann im Marketplace `update_information` und `download` für dieses Repo, danach Home Assistant neu starten.

## Abgleich mit dem Konto (ab 1.5.0, nur Karte)

Gebaut am 7.12.2026 (1.5.0–1.5.2): Prüft, ob bei Stornos und Rücksendungen das Geld zurückkam. Nichts wird gespeichert,
außer der Nutzer drückt „Als erstattet eintragen“.

- `_kontoLaden`: nur wenn `pebs_kontoauszuege.buchungen` da ist. Holt je Shop-Suchwort (`shopWorte`: erstes
  aussagekräftiges Wort des Shopnamens, Amazon auch „amzn“) die Buchungen ohne Umbuchungen ab Bestelldatum −5 Tage,
  höchstens 18 Monate zurück, dazu `daten` → `kennzahlen` (`von`, `stand`). Höchstens alle 15 Minuten, sofort nach
  einem neuen Import (Zustand von `sensor.pebs_kontoauszuege_letzter_import`, `KONTO_IMPORT`).
- Relevant (`kontoRelevant`): Positionen mit Preis und Bestelldatum, die storniert, zurückgeschickt, reklamiert oder
  schon als erstattet eingetragen sind.
- `_kontoAbgleich`: Gutschrift gleichen Betrags (±2 ct) vom Storno-/Rücksendetag −7 bis +90 Tage (nicht vor der
  Bestellung), sonst eine Gutschrift für die Summe mehrerer offener Positionen derselben Bestellung (±5 ct).
  Bestellnummer im Buchungstext (Amazon-Format `\d{3}-\d{7}-\d{7}`): gleiche Nummer geht vor, eine andere Nummer heißt
  andere Bestellung (`nrPasst`). Der Händler passt nur, wenn ein Wort mit dem Suchwort beginnt (`shopPasst`),
  zusammengeschrieben („mediamarkt“ ↔ „Media Markt“) nur bei Suchwörtern ab 7 Zeichen.
- Ergebnis `r._konto.art`: `gefunden` (Knopf „Als erstattet eintragen“ → `e`, `eb` über `_saveChanges`, bei einer
  Sammelgutschrift für alle Positionen), `fehlt` (Bezahlung auf einem erfassten Konto zu sehen, nach 14 Tagen bis zum
  Stand der Kontoauszüge keine Gutschrift), `wartet`, `unbezahlt` (Storno ohne Abbuchung), `unsichtbar` (Bezahlung
  nicht auf den erfassten Konten – andere Karte oder Gutschein), `nicht_gesehen` (als erstattet eingetragen, Gutschrift
  nicht gefunden), `reklamation` (nur reklamiert: Ersatz statt Erstattung ist in Ordnung).
- Anzeige: Zeile `.i-konto` an der Position (`_kontoZeile`), Chip an der Bestellung (`kontoChip`), Filter
  `konto_fehlt` („Erstattung fehlt laut Konto“) und `konto_da` („Erstattung auf dem Konto, nicht eingetragen“),
  Kachel „Fehlt laut Konto“ in der Übersicht; erklärt in der Hilfe der Karte und im README („Abgleich mit dem Konto“).
- Test mit erfundenen Daten: Node-Skript, das `normalize` und `BestelllisteCard.prototype._kontoAbgleich` mit einem
  Attrappen-Objekt aufruft (nicht im Repo); echte Bestellungen und Buchungen nur in Home Assistant prüfen.

## Erklärungen in der Karte

- Jede neue oder geänderte Funktion auch in den zugeklappten Erklärungen der Karte beschreiben – „Wichtig zu wissen“ (`_hilfeAllgemein`, im Kopf) und „So funktioniert's“ der Ansicht (`_hilfeAnsicht`, Übersicht bzw. Liste) –, damit man sie später nachlesen kann.
- Auf jeder beteiligten Seite: Nutzt eine Funktion eine andere peBs-Integration (z. B. peBs Kontoauszüge über den Dienst `bestellliste.bestellungen`), auch dort in deren Karte erklären.
- Baustein `_hilfe(key, titel, punkte, nachsatz)`: `<details class="pebs-hilfe" data-hilfe="…">`, leere Punkte fallen weg; Aufgeklapptes bleibt beim Neuzeichnen offen (`_hilfeOffen`). Eingebaut am 7.12.2026 (1.6.0).

## Dienst `bestellungen` für peBs Kontoauszüge (ab 1.12.0)

- Nur Antwort (`NUR_ANTWORT`), liest nur: `kern._bestellungen` sucht die Karte (`_liste_finden`, `logik.karten_finden`)
  und gibt die Zeilen so zurück, wie die Karte sie zeigt – Korrekturen eingerechnet (`logik.zeilen_wirksam`, Feld
  `korrigiert`), auf Wunsch nur ein `shop` bzw. `von`/`bis` (`logik.zeilen_filtern`). Antwort: `ok`, `quelle`
  (Dashboard der Liste), `daten` (Dashboard der Korrekturen), `stand`, `anzahl`, `bestellungen`. Keine Mails, kein
  Start-Schlüssel.
- peBs Kontoauszüge ruft den Dienst vor jeder Auswertung und nach `lovelace_updated` dieser beiden Dashboards auf und
  ordnet Amazon & Co. über Bestellnummer bzw. Betrag und Datum zu; die Warengruppe `g` wird dort zur Kategorie der
  Buchung (Vorgaben in deren `bestellungen.WARENGRUPPEN_STANDARD`, eigene Zuordnung des Nutzers im Tab „Kategorien“).
  Ändern sich Felder, die Antwort oder die Namen der Warengruppen (`WARENGRUPPEN` in der Karte), dort mitziehen – sonst
  passt die Zuordnung Warengruppe → Kategorie nicht mehr.
- Erklärung zugeklappt in der Hilfe der Karte: „Kategorien im Konto“.

## Weitere Amazon-Konten (vorbereitet ab 1.12.0)

- Bestellungen eines weiteren Amazon-Kontos kommen über Mails, die an das Postfach weitergeleitet werden: Die
  Claude-Aufgabe trägt dann `s` = „Amazon (<Name>)“ ein, nach `<AMAZON_KONTEN>` in `docs/abgleich-vorlage.md`
  (Empfängeradresse → Shop-Name). Weitergeleitete Bestellungen anderer übernimmt sie nur aus den dort eingetragenen
  Konten. Jeder Shop mit „Amazon“ im Namen gilt in peBs Kontoauszüge als Amazon. Erklärung zugeklappt in der Hilfe:
  „Zweites Amazon-Konto“.
- Ältere Bestellungen eines solchen Kontos gibt es nur über dessen Datenexport bei Amazon („Meine Daten anfordern“,
  Tabelle „Retail.OrderHistory“); daraus nur Bestellnummer, Datum, Artikel und Preis übernehmen.
- Stand Dez 2026: vorbereitet, aber nicht eingerichtet – in der geplanten Aufgabe ist noch kein weiteres Konto eingetragen.

## Position halten (gemeinsamer Baustein)

- `PebsPosition` steht vor den übrigen gemeinsamen Bausteinen und ist in allen peBs-Karten gleich (zuletzt aus peBs
  Kostenaufstellung 1.6.0) – Änderungen in allen Karten mitziehen. Eingebunden mit `PebsPosition.anbinden(this.shadowRoot)`
  direkt nach `attachShadow`: Was angetippt wurde, bleibt beim Neuzeichnen an seiner Stelle (verschwindet es, rückt das
  Nächste nach); ohne Tippen bleibt stehen, was oben im Bild ist. Eigenes Rollen, Mausrad, Tasten und eine Größenänderung
  des Bildes (Handy-Tastatur) beenden den Halt.
- Von selbst rollt die Karte nur über `PebsPosition.zeigen(el)`: nur so weit, dass der Anfang zu sehen ist
  (`{ ganz: true }`: das ganze Element, wenn es passt) – kein `scrollIntoView` mit `block: "start"`/`"center"`, nie von
  selbst ganz nach oben. `{ oben: true }` nur für Sprünge aus einer anderen Karte (Link mit Parameter).
- `PebsPosition` ab 1.15.1: fängt `wurzel.innerHTML = …` ab und hält die Höhe der Karte, bis die neue `ha-card` ihren
  Inhalt zeigt (Lit zeichnet erst im nächsten Microtask – vorher rollte die Seite beim Tippen ganz nach oben); beim
  Tippen gelten zuerst Elemente mit `data-…`/`id`, dann erst Klassen. Gleich in allen peBs-Karten (seit 24.12.2026).

## ✕ zum Leeren (ab 1.9.0, gemeinsamer Baustein)

- Wunsch des Nutzers (8.12.2026): in jedem Eingabe- und Suchfeld ein ✕ zum Löschen des Eingetippten. `PebsLeeren` in
  `custom_components/bestellliste/frontend/bestellliste-card.js` steht vor „Markieren und kopieren“ und ist in allen peBs-Karten mit Eingabefeldern gleich (am 8.12.2026 in
  14 Repos eingebaut) – Änderungen in allen Karten mitziehen; für neue Karten unverändert aus einer bestehenden nehmen.
  Eingebunden mit `PebsLeeren.anbinden(this.shadowRoot)` direkt nach `new PebsMarkieren(…)`. Neue Felder brauchen nichts: Der Baustein kennzeichnet sie selbst (MutationObserver, Attribut `data-pebs-x`).
- Verhalten: Steht etwas im Feld, zeigt es rechts ein ✕ – in Suchfeldern immer (`type="search"` oder „such“, „search“,
  „filter“ in Name, Klasse, Platzhalter bzw. `data-*` → `data-pebs-x="suche"`), in anderen Feldern nur mit Fokus, am
  Rechner auch beim Darüberfahren. Schmale Felder (unter 110 px, `data-pebs-x-eng`) bekommen ein kleineres ✕,
  mehrzeilige eins oben rechts (links vom Rollbalken). Tipp aufs ✕: Feld leer, `input` sofort, `change` beim Verlassen
  des Felds wie beim Tippen – oder sofort, wenn es nicht ausgewählt war; ein nicht ausgewähltes Suchfeld bekommt dabei
  keinen Fokus (am Handy geht keine Tastatur auf). Strg+Z gleich danach holt den Text zurück.
- Technik: Das ✕ ist ein Hintergrundbild im Feld (kein zusätzliches Element, das Layout bleibt); der Tipp in seinen
  Bereich wird in der Capture-Phase der Wurzel abgefangen (`pointerdown`, `mousedown`, `click`). Felder ohne Platzhalter
  bekommen `placeholder=" "`, damit `:placeholder-shown` „leer“ erkennt.
- Seit 28.12.2026 (Version 1.17.1): Kommt kein `pointerdown` an, prüft `mousedown` den Tipp – am Handy schluckt der
  Griff zum Vergrößern niedriger Textfelder (unten rechts, für Finger rund 30 px groß) sonst die Berührung, nur
  `mousedown` und `click` kommen an. Das betraf vor allem niedrige Textfelder (etwa 2 Zeilen ohne `min-height`).
- Ohne ✕ bleiben Datum und Uhrzeit, Haken, Schieber und Dateiauswahl, schreibgeschützte Felder und Felder mit
  `data-pebs-x="aus"` – für Felder mit eigenem Knopf zum Leeren: die Suche oben (`data-f="q"`, eigener Knopf `.clear`).
- Erklärt zugeklappt unter „Wichtig zu wissen“ (Punkt „✕ zum Leeren“).

## peBs-Verbund (ab 1.14.0)

- Zentrale im peBs Assistenten (ab 1.69.0, Beschreibung dort in `docs/verbund.md`). Dienst hier: `verbund_suchen`
  (nur Antwort, `kern._verbund_suchen` → `logik.verbund_suchen`): Bezüge `bestellnr:<Nummer>` → je Bestellung ein
  Treffer (titel, text mit Shop, Datum, Summe ohne Stornos, Stand; `link` {karte, parameter {pebs_suche}}). So zeigen
  Hinweise in peBs Kontoauszüge die passende Bestellung. Liest nur die Zeilen der Karte (mit Korrekturen), keine Mails.
- Karte: gemeinsamer Baustein `PebsVerbund` (gleich in allen peBs-Karten, nach „Weitergeben“) in aufgeklappten
  Bestellungen mit Nummer (`.o-verbund`, Bezug `bestellnr:<Nr>`). Sprung `?pebs_suche=<Nummer>` (`_sprungLesen`, auch
  bei `location-changed`): Liste mit dieser Suche, Filter leer, `PebsPosition.zeigen(…, { oben: true })`.

## Weitere zeigen: Ansicht bleibt stehen (ab 1.15.2)

- Jeder Knopf, der Zeilen nachlädt („Weitere zeigen“, „Alle … zeigen“), bekommt das Attribut `data-pebs-weiter` (bei
  Umschaltern nur zugeklappt). `PebsPosition` hält dann fest, was über dem Knopf steht; die neuen Zeilen wachsen nach unten.

## Dubletten (Regel für alle peBs-Integrationen, festgelegt am 27.12.2026)

- Wunsch des Nutzers: Vor jedem automatischen Anlegen oder Übernehmen prüfen, ob es das schon gibt.
  - Sicher doppelt: das neue Exemplar von selbst weg, das ältere bleibt mit allem, was daran hängt. Nur eine Meldung
    „… war eine Dublette“ – keine Aufgabe, zählt nirgends mit –, mit „Zurückholen“, wo es geht.
  - Unsicher: eine Frage „Ist das doppelt?“ mit Ja und Nein und beiden Dokumenten bzw. Einträgen direkt darunter
    (nebeneinander, am Handy untereinander). Nur dann eine Aufgabe.
  - Anderes Datum, anderer Betrag, andere Nummer oder eine andere Person im Haushalt: kein Doppel, keine Frage.
- Dokumente (Paperless, Synology Drive) prüft und löscht nur peBs Assistent; hier geht es um die eigenen Einträge.
  Vorbild: Repo peBs-ha-assistent, `dubletten_logik.py`, `dubletten.py`, in der Karte `_dublettenHtml` und
  `_dubletteFrageHtml` (dort in der CLAUDE.md: „Dubletten ab“).
- Diese Regel ist hier nur festgehalten. Was es in dieser Integration schon gegen Doppeltes gibt, steht oben; bei der
  nächsten passenden Änderung angleichen. Verlangt eine Regel oben ausdrücklich ein OK vor dem Löschen, vorher fragen.

## Aktualisieren-Knopf und „Zuletzt aktualisiert“ (feste Regel für alle peBs-Karten, 27.12.2026)

- Jeder Knopf, der Daten neu holt, nutzt den gemeinsamen Baustein `PebsAktualisieren` (Attribut `data-pebs-ak`, unverändert
  aus den anderen Karten): Solange es läuft, dreht sich das ⟳; danach kurz ✓ (grün) oder rot mit dem Grund. Holt die
  Integration von selbst Daten, setzt die Karte `data-pebs-ak="laeuft"`.
- Beim Knopf steht immer `pebsStand(zeit)`: „Zuletzt aktualisiert: TT.MM.JJJJ, HH:MM Uhr“ – mit Datum, nicht „Stand“,
  „heute“ oder „vor 5 Min.“. `zeit` ist der letzte gelungene Abruf der Integration; lädt der Knopf nur die Ansicht neu,
  der Zeitpunkt dieses Ladens. Nach dem Aktualisieren muss dort die neue Zeit stehen.
- `pebsStand` steht direkt hinter `PebsAktualisieren` und ist in allen peBs-Karten gleich.

## „Antworten“ im Baustein „Weitergeben“ (gemeinsamer Baustein, ab 1.15.0)

- Wunsch des Nutzers (20.12.2026): direkt unter Claudes Antwort antworten können, ohne woandershin zu springen.
- Unter der letzten beantworteten Rückfrage aus „Claude fragen“ steht „Antworten“ – das Feld öffnet sich genau dort
  (`fragenFormular(karte, k, auf)`), gesendet über `pebs_assistent.frage` mit `antwort_auf`; Claude sieht dabei Frage
  und Antwort davor. Erklärung zugeklappt in der Hilfe („Claude antworten (neu in 1.15)“). Abhaken durch Claude
  (`erledigen` → `<domain>.eintrag_erledigt`, peBs Assistent ab 1.68.0) gibt diese Karte nicht mit – ohne ändert sich
  nichts. Den Baustein in allen peBs-Karten gleich halten (Vorlage: eine aktuelle Karte, z. B. peBs Kontoauszüge).

## Sofort-Start: Aufgabe mit API-Auslöser (Stand 14.12.2026)

- Der Knopf ⟳ (`_abgleich_starten` → `_routine_feuern`) startet die Aufgabe, deren ID unter *Konfigurieren* steht
  (`routine_id`), mit dem Start-Schlüssel. Ein Token gilt nur für genau eine Aufgabe – ID und Token müssen
  zusammenpassen, sonst 401 („Start-Schlüssel abgelehnt“).
- Aufgaben, die Claude im Chat angelegt hat (`create_trigger`, auch in Chat-Projekten), haben als Auslöser nur einen
  Zeitplan, kein „+“ für API. Für den Knopf dann eine eigene Sofort-Aufgabe: claude.ai/code/routines → Neu →
  „Manuell einrichten“, Auslöser API, ein Repository auswählen (ohne wird es wieder eine Chat-Aufgabe), Connectoren
  Gmail und ha-mcp, Text wie die planmäßige Aufgabe. API-Auslöser und Token legt nur der Nutzer im Web an.
- Beim Nutzer so eingerichtet (14.12.2026): „Bestellliste – nächtlicher Abgleich“ (Zeitplan 02:47, im Chat angelegt,
  mit `update_trigger` änderbar) und „Bestellliste – Sofort abgleichen“ (API, im Web angelegt – nur der Nutzer kann sie
  im Editor ändern); `routine_id` zeigt auf die Sofort-Aufgabe. Beide tragen den vollen Text nach
  `docs/abgleich-vorlage.md` – ändert sich die Vorlage, beide Aufgaben anpassen. Der Editor schneidet über 20.000
  Zeichen ohne Warnung ab: danach prüfen, ob „## 8. Abschluss“ am Ende steht.
- README, Vorlage, Einrichtungsdialog (`translations/*.json`, Felder `routine_id` und `token`) und die Hilfe „So
  bekommst du den Schlüssel“ in der Karte (`_syncSettingsHtml`) beschreiben beide Wege (ab 1.16.1).

## Fragen an Claude als orange Zahl (ab 1.17.0, Regel für alle peBs-Karten mit „Claude fragen“)

- Wunsch des Nutzers (27.12.2026): Alles, was er in Home Assistant in ein Claude-Feld eingibt, bekommt eine orange Zahl
  und zählt in jedem Bereich mit, wo das geht – vom Absenden, bis die Antwort gesehen ist.
- Der Baustein „Weitergeben“ (gleich in allen peBs-Karten, Stand peBs Assistent 1.97.0) schickt beim Fragen den Reiter
  mit (`pebsReiter()` der Karte) und hat die Helfer `claudeAnzahl` (je Eintrag, Schlüssel wie bei
  `PebsWeitergeben.knoepfe`), `claudeJeReiter` (Fragen ohne oder mit unbekanntem Reiter zählen beim angegebenen Reiter,
  so ergeben die Reiter zusammen alle Fragen der Karte), `claudeZahl` (orange mit Sprechblase, `.pebs-claude-zahl`) und
  `claudeNeu` (in `set hass`: neu zeichnen, wenn sich die Zahlen ändern). Daten: `sensor.pebs_assistent_in_arbeit`,
  Attribute `claude_schluessel` und `claude_reiter`. peBs Menü-Zahlen färbt die Zahl grau, wenn „Fragen an Claude“ der
  Karte nicht mitzählt.
- Hier: keine Reiter – Zahl an jeder Bestellung (`bestellung:<key>` im Kopf `.o-title`), `set hass` zeichnet bei `claudeNeu` neu. Hilfe: Punkt in den Erklärungen.
- Neue Einträge mit „Claude fragen“ bekommen die Zahl ebenso, neue Bereiche die Summe ihrer Einträge.

## Veröffentlichung: Lizenz, Haftungsausschluss, keine echten Daten

Das Repo ist öffentlich. Seit 6.12.2026 gilt (so für alle peBs-Repos festgelegt):

- Lizenz MIT (Datei `LICENSE`). Die README endet mit dem Abschnitt „Haftungsausschluss“ (privates Hobbyprojekt,
  kostenlos und ohne Gewähr, Nutzung auf eigene Gefahr, darunter eine englische Zeile) – beim Überarbeiten der
  README stehen lassen.
- Tests, Beispiele und Kommentare nur mit erfundenen Namen und Orten (z. B. „Musterstadt“): keine echten Namen,
  Adressen, Koordinaten, Kennzeichen, Vertrags- oder Versichertennummern, Zugangsdaten oder Messwerte.

## KI direkt in Home Assistant? (geprüft am 6.12.2026, vorerst nicht)

- Frage des Nutzers: Könnte der Abgleich statt als geplante Claude-Aufgabe direkt in Home Assistant mit einer
  KI-Aufgabe (`ai_task.generate_data`) laufen?
- Ergebnis: gut machbar. Gmail ist in Home Assistant schon per IMAP eingebunden (Integration `imap`); die Integration
  könnte neue Bestellmails selbst holen, je Mail eine KI-Aufgabe mit festen Antwortfeldern (Shop, Bestellnummer,
  Artikel, Menge, Preis, Warengruppe, Status) aufrufen und Doppelte, Statusänderungen und die 14-/21-Tage-Regel im
  eigenen Code erledigen. Dafür müsste die Liste aus der Dashboard-Konfiguration (`custom:bestellliste-card`) in den
  Speicher der Integration umziehen; der Knopf ⟳ bräuchte dann keinen Start-Schlüssel mehr.
- Geschätzte Kosten mit OpenAI (Preise Stand 12/2026, etwa 300 Mails im Monat): unter 1 $ im Monat. Bestellmails
  enthalten Name und Adresse – kein Gratis-Angebot nehmen, bei dem der Anbieter die Daten auswerten darf.
- Entscheidung des Nutzers (6.12.2026): vorerst nicht, er will keine separaten Zahlungen. Der Abgleich bleibt die
  geplante Claude-Aufgabe (siehe „Sofort-Start: Aufgabe mit API-Auslöser“).

## Auswahllisten von A bis Z (gemeinsamer Baustein, ab 1.18.0)

- Regel für alle peBs-Karten (Wunsch des Nutzers vom 30.12.2026): alle Pull-Down-Felder alphabetisch von A bis Z – deutsch
  sortiert, Groß/klein egal, Umlaute beim Grundbuchstaben, Zahlen nach ihrem Wert.
- Baustein `PebsAz` (steht vor „✕ zum Leeren“, in allen peBs-Karten gleich – Änderungen überall mitziehen), eingebunden mit
  `PebsAz.anbinden(…)` direkt nach `PebsLeeren.anbinden(…)`. Er sortiert nach jedem Zeichnen jede `<datalist>` und jedes
  `<select>` mit dem Attribut `data-pebs-az`; die Auswahl bleibt erhalten. Oben bleiben Einträge mit leerem Wert („alle“,
  „automatisch“, „bitte wählen“), unten Einträge zum Neuanlegen (Wert beginnt mit „+“ oder „__“, oder ist „-“).
- Kein `data-pebs-az` bekommen Listen mit eigener Reihenfolge: Zeiträume, Jahre, Sortierung, Zustand, Einheiten, Stufen,
  Ja/Nein. Eine `<datalist>` mit eigener Reihenfolge bekommt `data-pebs-az="aus"`.
- Hier gekennzeichnet – `bestellliste-card.js`: `data-f="${key}" aria-label="${esc(allLabel)}"`, `data-ed="g"`.
- Neue Auswahllisten mit Namen (Personen, Kategorien, Konten, Gruppen …) immer mit `data-pebs-az` anlegen. Vorbild für
  Sortieren schon beim Erzeugen: peBs Geräteverwaltung (`az`, `azPaare`). Erklärt zugeklappt in der Hilfe der Karte
  („Auswahllisten von A bis Z“).

## Volle Breite (ab 1.19.0)

Regel des Nutzers (30.12.2026) für alle peBs-Karten: Die Karte nutzt immer die ganze Breite (100 %), passend zum Gerät.
Keine feste Höchstbreite (`max-width` in Pixeln) und kein `margin: 0 auto` am äußeren Rahmen der Karte (`:host`, `ha-card`,
äußerster Behälter). Begrenzt werden dürfen nur einzelne Teile im Inneren (Fenster, Hinweiszettel, Fließtext, einzelne Felder).
Im Dashboard steht eine Karte, die allein auf einer Ansicht ist, in einer Ansicht vom Typ `panel` – eine Abschnitts-Ansicht
(`sections`) begrenzt die Breite selbst. In der Karte zugeklappt erklärt („Volle Breite“).

## Fragezeichen und Zahnrad (ab 1.20.0, gemeinsamer Baustein `PebsLeiste`)

- Regel des Nutzers für alle peBs-Karten (30.12.2026, Muster: peBs FRITZ!Box-Infos 1.14.0): Erklärungen stehen nur hinter
  einem Fragezeichen, Einstellungen nur hinter einem Zahnrad – beide rechts außen in einer schmalen Zeile über der Karte.
  Nur die Zeichen öffnen (nicht die Zeile, kein Pfeil nach unten). Der Bereich geht direkt darunter auf: Erklärungen grün
  umrandet, Einstellungen blau (`#1976d2`), Kopf- und Fußzeile in der Rahmenfarbe mit Pfeil nach oben, beide schließen auf
  ganzer Breite. Abschnitte der Erklärungen als kräftige Balken: „Zu den Einstellungen“ (nur solange sie offen sind),
  „Zum Reiter …“ (nur der gerade offene Reiter – nicht überall dieselbe Hilfe), „Allgemein“.
- Baustein `PebsLeiste` (Block „Fragezeichen und Zahnrad (gleich in allen peBs-Karten)“, Vorlage: peBs-ha-update-ueberwachung (ab 1.3.0)) –
  unverändert übernehmen. Er hält Zeile und Bereiche in einem eigenen Knoten (`#pl`) und setzt ihn nach jedem Zeichnen an
  den Anfang des Schattenbaums: `PebsLeiste.zeichnen(this, { hilfe, einst, einstHilfe, geaendert, neu })` direkt nach
  dem Zeichnen, vor dem Anbinden der Klicks. Offen/zu: `PebsLeiste.offen(karte, name)`, `PebsLeiste.oeffnen(…)`.
- peBs Menü-Zahlen (ab 2.14.0): `pebsEinstellungenPlatz()` gibt `PebsLeiste.platz(this)` zurück – bei offenen
  Einstellungen `#pl-mz`, sonst `null`. Dort stehen die Schalter „Im Menü mitzählen“; Menü-Zahlen zeigt für die Karte kein
  eigenes Zahnrad mehr. Hat die Karte keine eigenen Einstellungen, zeigt sie das Zahnrad nur, wenn Menü-Zahlen nachfragt.
- In dieser Karte:
  - Der blaue Bereich ist genau dann offen, wenn es den Entwurf `this._settings` gibt (`_plZeichnen()` gleicht beides ab; `_openSettings`, Speichern und „Abbrechen“ wirken wie bisher). Der Kasten `.panel.settings` steht ohne Rahmen und Überschrift im Bereich; das Zahnrad in der Kopfzeile ist weg. Wer nicht ändern darf, sieht im Bereich nur die Schalter von Menü-Zahlen.
  - `_hilfeAnsicht()` steht unter „Zur Ansicht …“, `_hilfeAllgemein()` unter „Allgemein“ – `_renderTop` und `_render` rufen dafür `_plZeichnen()`.
- Auf- und Zuklappen: gemeinsamer Baustein `PebsKlappen` (unverändert aus peBs News 1.10.0), eingebunden mit
  `PebsKlappen.anbinden(shadowRoot)` – Doppelpfeil rechts an jeder aufklappbaren Zeile, ganze Zeile antippbar, Zeile
  „Zuklappen“ am Ende; ausnehmen mit `data-pebs-klapp="aus"`. Keine eigene `summary::after`-Gestaltung in der Karte.
- Neue Erklärungen weiter mit `_hilfe(…)` im betroffenen Reiter schreiben – sie landen von selbst hinter dem Fragezeichen.
  Nicht wieder unten in den Reiter oder als eigenen Reiter „Hilfe“/„Einstellungen“ bauen.
- Geprüft am 30.12.2026 im Test-Browser (echtes Chrome mit nachgebautem Home Assistant: Fragezeichen, Reiterwechsel,
  Zuklappen, Platz für Menü-Zahlen übersteht das Neuzeichnen); im echten Home Assistant vom Nutzer noch nicht angesehen.

### Zeilenfarben, Version in der Kopfzeile (ab 1.20.1, Baustein `PebsLeiste` wie in peBs-ha-youtube 1.26.5)

- Aufklappbare Zeilen im grünen und blauen Bereich hinterlegt (`--pl-zeile` grau, `--pl-zeile-offen` hellgrün/hellblau, oben und „Zuklappen“ unten) und schmaler.
- Im blauen Bereich keine Trennlinien (`section`, `hr`) und kein Leerraum vor den Überschriften-Balken.
- Versionsnummer rechts in der Kopfzeile: Getter `pebsVersion` der Karte (oder `version` an `PebsLeiste.zeichnen`); eigene Versionszeilen in Erklärungen/Einstellungen entfernt.

## Auswahl als helles Feld mit Liste (ab 1.21.0, gemeinsamer Baustein `PebsAuswahl`, Fassung 2)

- Entscheidung des Nutzers (1.1.2027, aus der Liste aller 166 Auswahlfelder): Nur die von ihm genannten Felder bekommen
  das helle Feld mit Liste wie „Gerätekategorie“ in peBs Geräteverwaltung – hier: Warengruppe im Bearbeiten-Formular (`data-ed="g"`). Alle anderen Auswahlfelder
  (Filter, Sortierung, Person, Einstellungen, Einheiten …) bleiben normale Auswahlfelder – nicht von selbst umbauen.
- `PebsAuswahl` (Fassung 2) steht vor „✕ zum Leeren“ und ist in allen Karten mit diesem Baustein gleich – Änderungen
  überall mitziehen. Eingebunden mit `PebsAuswahl.anbinden(wurzel, "<Auswahl>")` nach `PebsLeeren.anbinden(…)`; welche
  Felder, steht nur in dieser Auswahl. Das `<select>` bzw. `<input list>` bleibt im HTML, der Baustein blendet es aus
  und löst beim Wählen `change` (bei Feldern auch `input`) aus.
- Fassung 2 kann: `<input list="…">` (Vorschläge als Liste, Neues über „Suchen oder neu …“, leeren über die erste
  Zeile; `data-pebs-aw-neu="aus"` = nur Vorhandenes), `<select data-pebs-aw-neu>` (Neues über das Suchfeld, die neue
  `<option>` trägt `data-pebs-aw-eigen`; der Wert des Attributs nennt eine Option, die nicht gezeigt wird),
  `data-pebs-aw-schmal` (nur so breit wie der Text).
- Geprüft am 1.1.2027: der Baustein allein im Test-Browser (Handybreite); diese Karte nicht im Bild.
