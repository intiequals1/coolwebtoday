# Änderungsprotokoll

## 2026-12-31 – Kürzerer Seitenfuß (KI-unterstützt, Claude)

- **Prompt:**
  > bei dieser seite -  fehlt das menü. Weiters ist der foot aller seiten überladen. https://ai.dangulea.at/ und obsidian.dangulea.at sind nicht gut eingebaut und nicht überall verlinkt, wo sie es sein sollten und die menüs fehlen.
- Alle Seiten außer `404.html`, `assets/site.css`: Der Seitenfuß enthält nur noch Betreiber, Impressum, Datenschutz, AGB, Widerrufsrecht, KI-Hinweis, die beiden anderen Websites und Ko-fi. Entfernt sind der Satz zu den „Drei Orten“, der Hinweis zu Cookies (steht in der Datenschutzerklärung) und das Standdatum.
- Warum: Der Seitenfuß war überladen.

## 2026-12-30 – Verweis auf das Governed Coding Playbook (KI-unterstützt, Claude)

- **Prompt:**
  > Könntest du das governed coding playbook artefakt so wie es jetzt aussieht auf einer dafür erstellten seite - beachte das erstellte design für die neue ressourcen-seite - veröffentlichen. Evtl. Auch auf digitalpath und den beiden coolwebtoday seiten.
- `werkstatt.html`: Abschnitt zum Governed Coding Playbook mit Link auf die vollständige Fassung.
- Warum: Der vollständige Text steht nur auf dangulea.at, damit es eine maßgebliche Fassung gibt. KI-Einsatz, Lizenz und offener Prüfstand sind im Eintrag genannt.

## 2026-12-29 – Seite „Recht, verständlich erklärt“ und Leistungspunkte (KI-unterstützt, Claude)

- `recht.html` (neu), `assets/site.css`: erklärt Ablauf, Rücktritt und AGB mit Diagrammen, Textfassung und Tabelle. Verlinkt in `agb.html` und `journeys.html`, nicht im kurzen Seitenfuß.
- `agb.html` Punkt 3: Der Umfang einer Journey ergibt sich aus den Leistungspunkten im angenommenen Angebot. Bei jedem Punkt steht, wann er erledigt ist. Stand 29. Dezember 2026.
- `data/journeys.json`, `journeys.html`, `index.html`: Grundsatz und Schritt „Angebot“ passen zu den Leistungspunkten.
- Unverändert: persönliche Terminabstimmung, Absage ohne pauschale Gebühr (AGB Punkte 2 und 5) und Rechnung nach Abschluss der vereinbarten Gespräche (AGB Punkt 4). Die neue Seite gibt diese Regeln wieder.
- Warum: Der frühere Entwurf dieser Seite beschrieb noch die freie Terminwahl. Entwurf zur Prüfung, keine Rechtsberatung.

## 2026-12-29 – E-Mail-Anbieter in der Datenschutzerklärung (KI-unterstützt, Claude)

- `datenschutz.html`: mailbox.org als Anbieter des E-Mail-Postfachs genannt, Stand 29. Dezember 2026.
- Warum: Die Datenschutz-Grundverordnung verlangt, die Empfänger personenbezogener Daten zu nennen (Art. 13 Abs. 1 lit. e).

## 2026-12-28 – Rechnungszeitpunkt für Journeys (KI-unterstützt, ChatGPT)

- `data/journeys.json`, `agb.html` § 4: Laut Entscheidung des Betreibers erfolgt die Rechnung für Journeys nach Abschluss der vereinbarten Gespräche. Der vereinbarte Gesamtpreis und die Zahlungsfrist von 14 Tagen ab Rechnungsdatum bleiben bestehen; die bisherige Regel für andere Leistungen bleibt unverändert.
- Keine Änderung an Terminabstimmung, Direktkauf, Altverträgen, Absage- oder Widerrufsregeln. Entwurf zur Prüfung; keine Rechtsfreigabe.

## 2026-12-28 – Angaben an die persönliche Terminabstimmung angeglichen (KI-unterstützt, Claude)

- `termin.html`: „Gebuchte Journey“ und „Kein Termin passt?“ ersetzt, weil es keine öffentlichen Termine zur Auswahl gibt. Der Hinweis zu TERMINO steht nur noch einmal in der Datei.
- `datenschutz.html`: Der Absatz zu TERMINO nennt den Link als Teil der persönlichen Abstimmung, wie AGB Punkt 2. Stand 28. Dezember 2026.
- `impressum.html`: Telefonnummer ergänzt.
- `index.html`, `journeys.html`, `werkstatt.html`, `data/site.json`: Ersatztext „Die Kontaktadresse wird in Kürze ergänzt“ verweist jetzt auf das Impressum. Er erscheint nur, wenn die Kontaktdaten nicht geladen werden. Startseite: „anfragen“ statt „buchen“.
- `README.md`, `sitemap.xml`: Beschreibung und Datum nachgezogen.
- Warum: Nach der Umstellung auf persönliche Terminabstimmung passten einzelne Texte nicht mehr zum Ablauf. Für Verträge im Fernabsatz ist auch eine Telefonnummer anzugeben (§ 4 Abs. 1 Z 2 FAGG).

## 2026-12-28 – Terminabstimmung und vorsichtige Absageregel

- `agb.html`, Punkte 2 und 5: TERMINO wird nicht als öffentliche Direktbuchung angeboten; Nutzung zur Terminabstimmung erst nach unverbindlicher Anfrage und vorheriger persönlicher Vereinbarung. Die 50%-Pauschale bei später Absage und volle Gebühr bei Nichterscheinen durch eine individuelle Abstimmung ohne pauschale Stornogebühr ersetzt; zwingende gesetzliche Rechte bleiben unberührt. Stand der AGB auf 28. Dezember 2026 aktualisiert.
- `termin.html`, `journeys.html`, `data/journeys.json`, `data/site.json`, `README.md`: öffentliche Direktbuchungsroute entfernt, Link aus dem öffentlichen Konfigurationsdatensatz gelöscht und Buchungstext auf individuelle Abstimmung nach Anfrage umgestellt. Ein persönlicher TERMINO-Link kann nur anschließend direkt abgestimmt werden.
- Warum: Betreiberangabe zur Buchungsweise und Wunsch nach einer vorsichtigeren Stornoregel. Keine Aussage über die Gesetzeskonformität der vollständigen AGB oder die Ansprüche im Einzelfall.
- `robots.txt` war bereits vorhanden und enthielt `User-agent: *`, `Allow: /` und die Sitemap-Angabe; sie blieb unverändert.

## 2026-12-27 – Terminvorschläge an die einheitliche Kontaktadresse (KI-unterstützt, Claude)

- `data/site.json`: `terminEmail` ist jetzt claudiu@dangulea.at, wie `kontakt.email`.
- Warum: Auf der Website soll es nur eine Kontaktadresse geben.

## 2026-12-26 – Datenschutz: Protokolle zu Beratungsgesprächen (KI-unterstützt, Claude)

- `datenschutz.html`: Absatz zu Zweck, Inhalt, Rechtsgrundlage und Aufbewahrung der Gesprächsprotokolle; Stand 26. Dezember 2026.
- Warum: Das Impressum von dangulea.at verweist für die Verwendung der Protokolle auf diese Seite, der Absatz fehlte.

## 2026-12-22 – TERMINO-Buchungsliste 12.–22. Jänner 2027 (KI-unterstützt, Claude)

- `data/site.json`: `termino` mit der neuen Buchungsliste „Einstiegstermin: Digitalisierung“ (zehn Termine zu je 120 Minuten, 12. bis 22.01.2027), `stand` 2026-12-22.
- `termin.html`: Statt „Bitte gib bei der Buchung an, welche Journey du gebucht hast“ steht „Bitte buche mit derselben E-Mail-Adresse wie bei deiner Anfrage“. Die Liste erlaubt keine Kommentare; die Zuordnung zur Anfrage läuft über die E-Mail-Adresse.

## 2026-12-22 – Fragebogen für Digitalisierungsvorhaben als PDF (KI-unterstützt, Claude)

- `assets/fragebogen-digitalisierungsvorhaben.pdf`, `werkstatt.html`: ausfüllbares PDF, verlinkt unter „Werkzeuge der Werkstatt“.
- Datenschutz: Absatz zu Zweck, Rechtsgrundlage und Löschfrist der Angaben aus dem Fragebogen.
- Warum: Wer ein Vorhaben hat, kann es in etwa zehn Minuten strukturiert beschreiben. Das PDF ist ausfüllbar und überträgt selbst nichts; es wird per E-Mail zurückgeschickt.

## 2026-12-22 – Link „Freie Termine ansehen“ unter dem Ablauf (KI-unterstützt, Claude)

- `journeys.html`: Unter „So läuft es ab“ führt ein Link zu `termin.html`. Dort stehen der aktuelle TERMINO-Link aus `data/site.json` und das Formular für einen eigenen Terminvorschlag.
- Warum: Die Terminseite war bisher von keiner Seite aus verlinkt. digitalpath.at verlinkt ebenfalls auf `termin.html`, damit der wöchentlich neue TERMINO-Link nur an einer Stelle gepflegt wird.

## 2026-12-17 – Ablauf in fünf Schritten sichtbar (KI-unterstützt, Claude)

- `data/journeys.json`, `journeys.html`: Über den Journeys steht wieder „So läuft es ab“, jetzt mit dem E-Mail-Ablauf: Kauf anfragen, Angebot, Annahme mit Vertragsbestätigung (AGB und Widerrufsbelehrung), Termin über TERMINO oder nach Vereinbarung, Rechnung ohne Umsatzsteuer. Die bisherigen Schritte beschrieben den gesperrten Gumroad-Kauf und waren ausgeblendet.
- `termin.html`: „gekauft“ wird „gebucht“, weil Journeys nicht mehr über Gumroad gekauft werden.
- Warum: Vor Vertragsschluss muss klar sein, wie der Vertrag zustande kommt und was folgt; die Schritte entsprechen AGB Punkt 2 und 4 sowie den Vorlagen für Angebot, Vertragsbestätigung und Rechnung.

## 2026-12-17 – Produktbezogene Kaufanfragen per E-Mail (ChatGPT)

- Alle sieben Journey-Karten öffnen mit „Kauf anfragen“ einen vorbereiteten, unverbindlichen E-Mail-Entwurf. Empfänger aus `data/site.json`, Titel, ID, Preis und Dauer aus `data/journeys.json`. Ergänzbar: Zeitraum, Format, Personenzahl, Name. Kein automatischer Versand, keine Übernahme lokaler Werkzeugdaten.
- Anfrage, individuelles Angebot und ausdrückliche Annahme getrennt; AGB entsprechend angepasst. Keine Direktkauf-Freigabe, kein neuer Dienst. Historische Gumroad-Daten bleiben erhalten.

## 2026-12-17 – AGB: Vertragsschluss und Zahlung bei Anfrage (KI-unterstützt, Claude)

- `agb.html`, Punkt 2: Seit der Kaufsperre nannte die AGB keinen Zeitpunkt des Vertragsschlusses mehr. Ergänzt: Auf eine Anfrage hin kommt der Vertrag mit der Bestätigung von Termin, Ort oder Format und Gesamtpreis per E-Mail zustande (Wortlaut wie vor dem 17.12.2026).
- `agb.html`, Punkt 4: Für Verträge per E-Mail ist der bestätigte Gesamtpreis der Endpreis, ohne Umsatzsteuer (Kleinunternehmer, § 6 Abs. 1 Z 27 UStG), Zahlung per Rechnung binnen 14 Tagen (wie vor dem 17.12.2026). Der Satz zu Gumroad bleibt für bestehende Käufe.
- Warum: Verbraucher müssen vor Vertragsschluss den Gesamtpreis einschließlich aller Steuern kennen (WKO, „Allgemeine Grundsätze der Preisauszeichnung“, https://www.wko.at/oe/wettbewerbsrecht/allgemeine-grundsaetze-preisauszeichnung). Verträge, die nur per E-Mail geschlossen werden, fallen nicht unter die Rücktrittsfunktion nach § 13a FAGG (WKO, https://www.wko.at/internetrecht/e-commerce-widerrufsbutton-webshop); die Widerrufsbelehrung gilt unverändert.

## 2026-12-17 – Prioritäre Schutzmaßnahmen (KI-unterstützt, ChatGPT)

- Kaufverlinkung auf der Website standardmäßig gesperrt (`data/site.json`, `checkout.enabled`); unverbindliche Anfrage und bestehende Terminabwicklung bleiben möglich. Der externe Shop wird dadurch nicht gesperrt.
- Pauschalen Haftungsausschluss durch gesetzliche Haftungs- und Gewährleistungsbestimmungen ersetzt. Datenschutz um externe Kauf-/Terminwege sowie freiwillige Weitergabe ergänzt. Kein Anspruch auf Nutzungsrechte an lokalen Eingaben.
- Bestätigungsdialog und dessen Speicherzugriff entfernt; Datenschutzlink bleibt dauerhaft im Footer. Steckbrief im Terminformular nicht mehr vorausgewählt.
- Vor erneuter Kauf-Freigabe: Gumroad-Leistungsformat, Vertragsrolle, Steuer/Endpreis, Datenschutz und § 13a FAGG nachweisen; keine behauptete Rechtskonformität. Quellen: https://ris.bka.gv.at/Dokumente/Bundesnormen/NOR40279256/NOR40279256.html · https://gumroad.com/terms · https://gumroad.com/help/article/70-can-i-sell-services · https://dsb.gv.at/faqs/datenschutz-cookies · https://www.termino.gv.at/meet/de/privatsphaere (Abruf 2026-12-17). Browser- und Checkout-End-to-End-Test ausstehend.

## 2026-12-17 – Direkt kaufen, Termin über TERMINO, Terminseite

### Was geändert wurde

- `journeys.html`, `data/journeys.json`: Jede Journey hat den Button „Auf Gumroad kaufen“ (Feld `gumroad`) und das Schild „Direkt buchbar“ (Status `kaufbar`). Über der Liste steht „So läuft es ab“ in drei Schritten (Feld `ablauf`): kaufen und im Checkout freiwillig Wunschtermine und Vorhaben eintragen; Termin auf TERMINO wählen, freigegeben jeweils eine Woche im Voraus; Bestätigung per E-Mail. Das Feld `buchung` (Anfrage per E-Mail vor dem Kauf) entfällt.
- `termin.html` (neu, `noindex`): Ziel des Links nach dem Kauf. Zeigt den aktuellen TERMINO-Link aus `data/site.json`, die gekaufte Journey mit ihren Stationen und ein Formular „Kein Termin passt?“. Das Formular öffnet eine fertige E-Mail an `terminEmail` mit Journey, Stationen, Wunschterminen, Personenzahl, Vorhaben und auf Wunsch dem Ideen-Steckbrief aus dem Browser. Die Seite selbst sendet nichts und lädt keine externen Dienste.
- `data/site.json`: neue Felder `terminEmail` und `termino` (`url`, `ab`, `bis`).
- `agb.html`, Punkt 2 und 4: Der Vertrag kommt mit dem Kauf im Gumroad-Checkout zustande; Termin danach über TERMINO oder per Vorschlag, Bestätigung per E-Mail.
- `README.md`: Felder `status`, `gumroad`, `ablauf` und Abschnitt „Termine freigeben“.

### Warum

- Der Betreiber hat festgelegt: Journeys werden direkt auf Gumroad gekauft, Termine stellt er jeweils eine Woche im Voraus auf TERMINO bereit, und das soll vor dem Kauf so einfach wie möglich erkennbar sein.
- TERMINO rät, Buchungslisten mit Buchungen nicht nachträglich zu bearbeiten. Deshalb gibt es jede Woche eine neue Liste mit neuem Link; `termin.html` bleibt als fester Link in Gumroad gleich.

## 2026-12-17 – Journey-Preise an digitalpath.at und aladen.at angeglichen

### Was geändert wurde

- `data/journeys.json`: Preise als Mindestpreise pro Person wie auf digitalpath.at und im Gumroad-Shop aladen.at: Eine Idee klären 105 €, Mit KI an der eigenen Idee arbeiten 155 €, Einen wiederkehrenden Ablauf automatisieren 155 €, Aus Daten eine Antwort gewinnen 130 €, Wissen zur Idee ordnen 105 €, Einen klickbaren Prototyp bauen und testen 205 €, Die eigene Arbeit mitgestalten 155 € (bisher 49 bis 120 € als Endpreise). `preishinweis` nennt Mindestpreise mit freiwilliger höherer Zahlung, `buchung` den Kauf über Gumroad nach Bestätigung.
- `data/journeys.json`, `journeys.html`: Neues optionales Feld `hinweis`. Bei „Eine Idee klären“ steht, dass der Ideen-Steckbrief kostenlos selbst ausgefüllt werden kann und was die Journey darüber hinaus bietet, mit Link zum Steckbrief.
- `index.html`: „ab 49 €“ wird „ab 105 €“.
- `agb.html`, Punkt 4: Mindestpreise statt Endpreise; Zahlung über den Gumroad-Checkout statt Rechnung mit 14 Tagen Zahlungsziel. Stand 17. Dezember 2026.
- `README.md`: Preisbeispiel, Feld `hinweis` und Prüfpunkt „Journey-Preise“ aktualisiert. `data/site.json`: Stand 17. Dezember 2026.

### Warum

- Die drei eigenen Seiten nannten für dieselben Journeys unterschiedliche Preise und Preisarten (coolwebtoday.org 49–120 € Endpreis, digitalpath.at und aladen.at 105–205 € Mindestpreis). Der Betreiber hat die Preise von aladen.at als Mindestpreise pro Person für alle drei Seiten festgelegt; gebucht wird über Gumroad.
- Der Ideen-Steckbrief führt kostenlos zum selben Ergebnis, das „Eine Idee klären“ verspricht. Der Hinweis macht den Unterschied sichtbar: die gemeinsame Prüfung der Annahmen und die Schärfung des ersten Schritts.

## 2026-11-16 – Hinweis „im Aufbau“

### Was geändert wurde

- Alle Seiten mit Kopfzeile (`404.html` hat keine): Unter der Kopfzeile steht auf jeder Seite der Hinweis „Diese Website ist noch im Aufbau. Inhalte und Funktionen werden laufend ergänzt und verbessert.“, gleichlautend mit dangulea.at. Stile in `assets/site.css`.

### Warum

- Auf Wunsch des Betreibers tragen alle eigenen Websites denselben Hinweis zum Entwicklungsstand. Das macht sichtbar, dass Inhalte und Funktionen sich noch ändern.

## 2026-11-16 – Satz zur Verbraucherschlichtung entfernt

### Was geändert wurde

- `impressum.html`: Der Abschnitt „Verbraucherschlichtung“ mit dem Satz „Ich bin weder bereit noch verpflichtet, an Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle teilzunehmen.“ ist entfernt.

### Warum

- Die Formulierung stammt aus dem deutschen Verbraucherstreitbeilegungsgesetz (§ 36 VSBG). Für ein österreichisches Einzelunternehmen gilt das Alternative-Streitbeilegung-Gesetz (AStG). Nach § 19 AStG muss nur informieren, wer sich zur Teilnahme an Schlichtungsverfahren verpflichtet hat oder gesetzlich dazu verpflichtet ist. Wer das nicht ist, braucht vorab keinen Hinweis auf der Website (WKO, „Alternative Streitbeilegung in Verbraucherangelegenheiten“).
- Ob im Einzelfall eine Schlichtung in Frage kommt, bleibt damit offen. Der Satz legte das vorab unnötig und schroff ablehnend fest. Kommt es zu einem konkreten Streitfall, der sich nicht direkt lösen lässt, ist dann zu sagen, ob man an einem Verfahren teilnimmt (§ 19 Abs. 3 AStG).
- Auf Rückfrage des Betreibers, der den Satz für unsicher und unpassend formuliert hielt.

## 2026-11-16 – Datenschutzhinweis

### Was geändert wurde

- `assets/site.js`, `assets/site.css`: Auf allen Seiten mit `site.js` erscheint am unteren Rand ein Datenschutzhinweis. Er informiert nur: keine Cookies, kein Tracking, keine externen Dienste; Werkzeug-Eingaben bleiben im Browser. Es gibt keine Auswahl und keine Einwilligungsabfrage. „Verstanden“ schließt den Hinweis und speichert im localStorage den Schlüssel `cwt.datenschutzhinweis.v1` mit dem Wert `geschlossen`. Ist localStorage gesperrt, verschwindet der Hinweis nur für den aktuellen Seitenaufruf.
- `datenschutz.html`: neuer Abschnitt „Datenschutzhinweis“ (Zweck, Schlüssel, Speicherdauer, Rechtsgrundlage § 165 Abs. 3 TKG 2021), Punkt in „Kurz gesagt“ ergänzt, Stand 16. November 2026.
- `data/site.json` und die statischen `data-stand`-Ersatztexte: Stand 16. November 2026.

### Warum

- Am 16.11.2026 wurden alle eigenen Websites (dangulea.at, erp.contact, ethics.at, digitalpath.at, coolwebtoday.org) live geprüft: Cookies, Browser-Speicher und angefragte Hosts. Anlass war, dass dangulea.at Schriftarten bis dahin von Google-Servern geladen hatte.
- coolwebtoday.org war bereits sauber: nur Anfragen an die eigene Domain, lokale Schriften, keine Cookies, localStorage nur nach eigener Eingabe in den Werkzeugen. Das ist in der Datenschutzerklärung korrekt beschrieben.
- Der Hinweis wurde auf Wunsch des Betreibers für alle Seiten einheitlich eingeführt. Damit sehen Besucherinnen und Besucher sofort, dass nichts nachverfolgt wird, und finden die Datenschutzerklärung mit einem Klick.
- Eine Einwilligung wird bewusst nicht abgefragt. Die Seite setzt nichts ein, was eine Einwilligung erfordert. Ein „Akzeptieren“-Knopf würde etwas anderes suggerieren (vgl. DSB-FAQ zu Cookies: Einwilligung nur für technisch nicht notwendige Cookies und vergleichbare Speicherungen).
- Das Schließen wird gemerkt, damit der Hinweis nicht bei jedem Seitenaufruf wiederkommt. Diese Speicherung selbst ist in der Datenschutzerklärung offengelegt.

## 2026-11-16 – Verweis auf die ePrivacy-Richtlinie

### Was geändert wurde

- Datenschutzerklärung, Abschnitt „Datenschutzhinweis“: Neben § 165 Abs. 3 TKG 2021 steht jetzt auch die zugrunde liegende EU-Norm, Art. 5 Abs. 3 der ePrivacy-Richtlinie 2002/58/EG.

### Warum

- Auf Hinweis des Betreibers. § 165 Abs. 3 TKG 2021 setzt die Vorgabe der ePrivacy-Richtlinie für das Speichern von Informationen im Endgerät in österreichisches Recht um. Der Doppelverweis macht für Leserinnen und Leser außerhalb Österreichs nachvollziehbar, auf welcher Regel die einwilligungsfreie Speicherung beruht.
