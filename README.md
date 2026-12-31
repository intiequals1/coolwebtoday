# CoolWebToday – Website mit Toolwerkstatt

Statische Website für www.coolwebtoday.org. Kein Build-Schritt, keine eingebundenen externen Dienste, keine Cookies. Der Datenschutzlink bleibt im Footer; kein Bestätigungsstatus wird gespeichert. Externe Dienste werden erst durch bewusste Nutzerhandlungen geöffnet. Änderungen und Gründe stehen in `CHANGELOG.md`.

## Aufbau

```
index.html              Startseite: Vorhaben, drei Wege, Grundsätze, Stand
werkstatt.html          Toolwerkstatt: eigene Werkzeuge + Werkzeugwand (Katalog mit Filtern)
journeys.html           Kuratierte Journeys (aus data/journeys.json)
werkzeuge/              Eigene Werkzeuge, laufen nur im Browser (localStorage)
  steckbrief.html       Ideen-Steckbrief → Markdown im Aufbau des digitalpath-Labors
  logbuch.html          Hürden-Logbuch → Markdown oder CSV
  ki-auftrag.html       KI-Auftrag-Baukasten → Text zum Kopieren
impressum.html          Impressum (§ 5 ECG, § 25 MedienG)
datenschutz.html        Datenschutzerklärung
agb.html                AGB für Journeys
recht.html              Erklärt AGB und Ablauf mit Diagrammen; bei Änderungen an agb.html mitziehen
widerruf.html           Widerrufsbelehrung mit Muster-Widerrufsformular (FAGG)
data/site.json          Kontakt-E-Mail und Stand der Seite
data/werkzeuge.json     Werkzeugkatalog
data/journeys.json      Journeys
assets/                 CSS, JS, Schriften (selbst gehostet, SIL Open Font License)
CNAME                   Eigene Domain für GitHub Pages
legal-check.json        Einstellungen für den Rechts- und Mindestangaben-Check
scripts/legal-check/    Skript dazu (Kopie aus digitalpath-site)
```

## Inhalte aktualisieren

Alle laufend gepflegten Inhalte stehen in `data/`. Nach einer Änderung genügt ein Commit; die Seiten lesen die Dateien beim Laden.

### Werkzeug ergänzen (`data/werkzeuge.json`)

Einen Eintrag in `werkzeuge` hinzufügen:

```json
{
  "id": "kurzer-name",
  "name": "Anzeigename",
  "kategorie": "ki | automatisierung | daten | wissen | gestalten | zusammenarbeit | barrierefreiheit",
  "wofuer": "Ein Satz: wofür beim Umsetzen einer Idee.",
  "schritte": ["klaeren", "bauen", "pruefen", "teilen"],
  "betrieb": "lokal | browser | cloud | selbst-hosten",
  "lizenz": "open-source | quelloffen | proprietaer",
  "konto": "nein | optional | ja",
  "einstieg": "leicht | mittel | fortgeschritten",
  "hinweis": "Datenschutz, Grenzen, Voraussetzungen.",
  "url": "https://…",
  "erfasst": "JJJJ-MM"
}
```

Beim Prüfen eines bestehenden Eintrags `erfasst` aktualisieren und oben `stand` auf das Prüfdatum setzen. Die `id` wird in Journeys referenziert; nicht ändern, solange eine Journey sie nutzt.

### Journey ergänzen oder ändern (`data/journeys.json`)

- `status`: wird derzeit nicht ausgewertet. Alle Journeys tragen das Schild „Unverbindliche Anfrage“.
- `gumroad`: Historische Produktseite im externen Shop (aladen.at). Die Journey-Karten bieten derzeit ausschließlich „Kauf anfragen“ per `mailto:` an. Empfänger aus `data/site.json` (`kontakt.email`); Betreff und Inhalt aus den Journey-Daten. Der Nutzer sendet den Entwurf selbst. Keine automatische Übermittlung, keine Bestellung durch Klick. Eine spätere Checkout-Freigabe erfordert eine gesonderte Änderung nach dokumentierter Prüfung.
- `preis`: `null` zeigt „Preis folgt“, sonst den Text, z. B. `"105 € Mindestpreis pro Person"`. Die Preise gleichen denen auf digitalpath.at und aladen.at (Gumroad); bei Änderungen alle drei Orte anpassen.
- `hinweis` (optional): `text`, dazu optional `url` und `linktext`; erscheint als Zusatzzeile unter „Dauer und Format“.
- `ablauf`: Liste der Schritte „So läuft es ab“ oberhalb der Journeys; Text vor dem ersten „: “ wird fett.
- `preishinweis`, `buchung`, `ermaessigung`: Hinweise oberhalb der Liste.

### Termine abstimmen (`data/site.json`, Seite `termin.html`)

Journeys werden unverbindlich angefragt; Termin und Leistung werden im individuellen Angebot vereinbart. Es gibt keine öffentliche TERMINO-Direktbuchung und keinen öffentlich auslesbaren Terminlink. Nur nach einer Anfrage und vorherigen persönlichen Vereinbarung kann ein persönlicher TERMINO-Link direkt an die betreffende Person geschickt werden. Daher bleibt `data/site.json` ohne öffentlichen Buchungslink (`termino.url` ist leer). Die Seite `termin.html?journey=<id>` zeigt den Abstimmungshinweis und ermöglicht einen eigenen Terminvorschlag per E-Mail; sie zeigt keine freien Slots und keinen TERMINO-Link.
- `stationen[].werkzeuge`: IDs aus `werkzeuge` oder `eigene` (`steckbrief`, `logbuch`, `ki-auftrag`).

### Kontakt eintragen (`data/site.json`)

`kontakt.email` setzen. Danach erscheint die Adresse auf allen Seiten, und „Kauf anfragen“ öffnet eine E-Mail. Ohne JavaScript verweisen die Seiten auf das Impressum.

## Lokal ansehen

Die Seiten laden JSON-Dateien, deshalb über einen kleinen Server öffnen, nicht per Doppelklick:

```
python3 -m http.server 8000
```

Dann http://localhost:8000 im Browser öffnen.

## Rechts- und Mindestangaben prüfen

```
python3 -I scripts/legal-check/check_site.py --root .
```

Der Check läuft auch bei jedem Pull Request, bei Änderungen auf `main` und montags. Er meldet fehlende Links auf Impressum und Datenschutz, abweichende E-Mail-Adressen und extern geladene Ressourcen. Er blockiert nichts und ersetzt keine rechtliche Prüfung.

## Veröffentlichen mit GitHub Pages

1. Neues Repository anlegen (z. B. `coolwebtoday`) und den Inhalt dieses Ordners hochladen.
2. Repository → Settings → Pages: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Unter „Custom domain“ `www.coolwebtoday.org` eintragen (die Datei `CNAME` enthält sie bereits).
4. DNS beim Domain-Anbieter:
   - `www` als CNAME auf `<github-benutzername>.github.io`
   - Domain ohne `www` (Apex) als A-Einträge auf 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - optional AAAA: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
5. Wenn das Zertifikat ausgestellt ist: „Enforce HTTPS“ aktivieren.

Hinweis: coolwebtoday.org leitet derzeit von https auf http um. Nach der Umstellung auf GitHub Pages übernimmt GitHub das Zertifikat.

## Vor dem Livegang

- [ ] Impressum, Datenschutz, AGB und Widerrufsbelehrung rechtlich prüfen lassen
- [x] Journey-Preise bestätigt (105 bis 205 € Mindestpreis pro Person, gleich wie digitalpath.at und aladen.at)
- [ ] Journey-Inhalte und Dauer prüfen und bei Bedarf in `data/journeys.json` anpassen
- [ ] Werkzeugkatalog: Einträge einmal selbst gegenprüfen
