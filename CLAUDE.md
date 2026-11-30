# business — Clickculture (lokale Performance-Marketing-Agentur)

## Auf einen Blick

Aufbau der Agentur **Clickculture** — Performance-Marketing für eine fokussierte lokale Nische.
Modell zu 100 % nach dem erprobten Playbook (`grundlagen/agentur-playbook.md`, aus einem
Partner-Modell mit 25+ Klienten). Kern: **Werbung (Meta + Google Ads) → Leads → Aufträge** für den
Klienten, drumherum ein **System** (Landingpage + Speed-to-Lead + Reporting). Wir verkaufen kein
„Ads-Schalten", sondern ein komplettes Kundengewinnungs-System. Ziel: **10k+/Monat** wiederkehrend,
schlank und kopierbar.

**Autorität:** `grundlagen/agentur-playbook.md` ist die Grundlage. Alles andere setzt es konkret um.
Direkte Anweisungen des Nutzers im Chat haben Vorrang.

## Zwei getrennte Geschäfte in diesem Repo

1. **Agentur Clickculture** (alles Weitere in dieser Datei: Beauty, Kfz, Küchenstudios, Photovoltaik, Chinatown,
   `anleitungen/`, `grundlagen/`). Bleibt unverändert.
2. **Webseitenbau** als eigenes Geschäft: Webseiten für beliebige Unternehmen, egal ob Restaurant,
   Café, Werkstatt oder Küchenstudio. Es sind einfach Webseiten, kein Agenturkunde.

**Für den Webseitenbau gilt ausschließlich `.claude/skills/10k-websites/SKILL.md` plus seine
`references/`.** Unverändert, so wie der Nutzer den Skill geliefert hat: seine Phasen, seine Gates,
sein Deploy-Weg, seine Standards. Nicht vermischen, in keine Richtung. Also keine Agentur-Preise,
keine Kfz-Leitplanken, keine LP-Vorlage und kein Service-Baukasten in einer Webseite, und umgekehrt
ändert der Skill nichts an der Agentur-Doku. Andere Webseiten- oder Design-Skills laufen nicht
nebenher; `10k-websites` regiert allein.

Gebaute Webseiten liegen unter `nischen/<name>/`, weil der Nutzer dort sucht. Aufbau je Seite:
`seite/` (das, was online geht), `arbeitsdateien/` (Rohmaterial, bleibt lokal) und
`design-paket.md` (der Plan vor der Generierung). Dazu meist `vorschau/` plus `tools/`, eine
selbstenthaltende Datei zum Herzeigen — außer wenn der Öffnen-Knopf direkt auf `seite/` zeigen
kann, siehe Alex.

Gebaute Seiten: **`nischen/tagwerk/`** (Demo, erfundene Kaffeemarke),
**`nischen/alex-aussenanlagen/`** (echter Kunde, Pfullendorf) und
**`nischen/wakepark-pfullendorf/`** (Wasserskianlage am Seepark Linzgau).

## Dritter Bereich: persönliche Entwicklung (kein Geschäft)

`entwicklung/` ist ein **6-Monats-Programm zur Persönlichkeitsentwicklung** für den Nutzer
persönlich (01.10.2026 – 28.03.2027, während des Dienstes in der Kaserne). Es hat mit der
Agentur und dem Webseitenbau **nichts** zu tun und wird nicht mit ihnen vermischt — keine
Agentur-Sprache, keine Kunden, keine Preise.

Kern: jeden Abend ein kleines Versprechen ins Heft (180-mal), jede Woche eine konkrete
Aufgabe, jeden Monat eine Prüfung mit drei prüfbaren Kriterien. Sechs Monatsthemen:
Hinschauen · Nein sagen · Menschen verstehen · Fragen und Zuhören · eigene Regeln ·
zurück ins Geschäft. Dazu eine eigene Spur zum Loskommen nach der Trennung.
Alle harten Regeln sind mit Forschung belegt (`entwicklung/forschung/quellen.md`), samt
ehrlichem Abschnitt, was **nicht** belegt ist.

**Sprache: bewusst einfach — das ist eine ausdrückliche Vorgabe des Nutzers.** Alles in
einfachen, kurzen Sätzen, ausführlich, mit Schritt-für-Schritt-Anleitungen, damit er nie
überlegen muss, was zu tun ist. Fachwörter sind rausgeschrieben oder direkt erklärt (Glossar
in `wie-es-funktioniert.md`). Feste Begriffe, die überall gleich heißen: **das Heft · das
Versprechen · die drei Zeilen · die Aufgabe der Woche · die Beobachtungsfrage · die
Sonntagsfragen · die Monatsprüfung · der Selbsttest.** Keine neue Fachsprache einführen —
kein „Gate", kein „Register", kein „Protokoll", kein „Prompt".

**Für die Zeit des Programms gilt:** Das Business liegt von Oktober bis Februar auf Standby,
ab März kommt es kontrolliert zurück. Wochenenden zu Hause sind ausdrücklich business-frei.
In [`entwicklung/werkzeuge/mit-claude-arbeiten.md`](entwicklung/werkzeuge/mit-claude-arbeiten.md)
stehen fünf feste Termine mit fertigen Texten zum Kopieren (Monatsabrechnung · wenn es nicht
läuft · Gespräch nachbesprechen · Regeln prüfen · Schluss-Abrechnung). Bei diesen Terminen ist
**Ehrlichkeit wichtiger als Ermutigung** — eine nicht bestandene Monatsprüfung wird so
benannt, nicht schöngeredet.

**Läuft außerdem:** ein Artifact als Handy-Begleiter (Feldkompass — zeigt täglich von selbst,
was dran ist) und eine tägliche Routine um 12:00, die eine Push-Meldung mit der Tagesaufgabe
aufs Handy schickt. Die Routine trägt den Wochenplan im Prompt — wird der Plan geändert,
muss die Routine mitgeändert werden.

---

## Nischen der Agentur

| Nische | Status | Ordner |
|---|---|---|
| **Beauty** (Laser, Permanent Make-up, Faltenbehandlung, Bleaching) | **aktiver Fokus** (seit 20.11.2026), fertig gebaut, Probelauf steht an | `nischen/beauty/` |
| Kfz-Betriebe | zurückgestellt, vollständig erhalten | `nischen/autowerkstaetten/` |
| Küchenstudios | zurückgestellt, vollständig erhalten | `nischen/kuechenstudios/` |
| Photovoltaik | **pausiert seit 20.11.2026**, vollständig erhalten, nicht löschen. Grund: ein Kontakt aus der PV-Branche berichtet, dass Meta- und Google-Ads dort schwach laufen | `nischen/photovoltaik/` |

**Beauty (aktiv), Version 3 seit 21.11.2026 (Nutzer-Vorgaben):** Start auf **Provision** (Vorschlag 15 % vom ersten Kauf jeder Neukundin innerhalb von 3 Monaten; Leistungen mit Häkchen „erst Beratung“ werden als „Beratung …“ mit „ab“-Preis buchbar, keine Grundgebühr, kein Onboarding; Rechnung am 1. für den Vormonat aus den gemeldeten Beträgen). **Nur Meta-Ads** (Google erhalten, aber aus Ablauf, Vertrag und Schritten raus). **Angebot frei eintragen** (Werberegeln nach Behandler-Art über `REGELN_VON_BEHANDLER`, allgemeine Texte `ALLGEMEIN` in module.py). Formular: Adresse getrennt, Groß/klein automatisch, Pflichtfelder, Kalender als Wochenraster zum Antippen, Takt automatisch 15 Min., „Kundendaten ändern“ über die Team-Seite. Schritte-Seite: alle Felder Pflicht, jeder Schritt änderbar, Hinweise vor dem Termin allgemein plus je Leistung (Spalte „Hinweise je Leistung“, JSON; Mails zeigen die der gebuchten Leistung zuerst). Vereinbarung als **PDF mit Annahme-Nachweis** (Name, Zeit, Browser, SHA-256-Prüfsumme, Kopie an Studio und Agentur, Blatt „Verträge“). Telefonnummern behalten die 0 (`telLesen_`). Terminseite: **großer Wochenkalender** (freie Zeiten aus dem Google-Kalender des Studios). **Gewinnspiel mit Terminbuchung** (nur wo `regeln.verlosung`): Team-Seite Gewinn/Start/Teilnahmeschluss/Ziehung → Banner auf der Terminseite (kommt mit den freien Zeiten), Teilnahmebedingungen `?a=tnb` (Portal), Ziehung nur unter Teilnehmenden, die im Zeitraum erschienen sind. **Anzeigen Fassung 2 (21.11.2026, Bericht `reports/Verkaufsstarke Beauty Anzeigen Meta.md`):** aufs Bild nur Kicker, Angebot als Überschrift, eine Unterzeile, Knopf; großes Foto; alles andere in den Anzeigentext. **Neukundenangebot** (freiwillig) → Angebots-Anzeige `ANGEBOT_ANZEIGE`, wenn kein Gewinnspiel läuft. **Gewinnspiel ist die Hauptschiene (Nutzer 21.11.2026):** mehrere Gewinne (Hauptgewinne = stärkste Leistungen + Zusatzgewinne/Rabatte, eine Zeile je Gewinn), **Teilnahme = Termin buchen, Teilnahmeschluss offen, keine Ziehung durch die Zentrale** (läuft außerhalb, Nutzer 23.11.2026), nach außen nur Gewinn + Teilnahme + kurze Teilnahmebedingungen; Anzeigen-Stil `g` (Foto ganz, „Gewinnspiel“ + „Wert … €“, Nutzen-Zeile aus `NUTZEN`, „Gewinne …“ groß, Zusatzgewinne kurz „+ 5 Rabatte bis zu 40 %“, Knopf **„Termin buchen & gewinnen“** (Lösung A: Gewinnspiel = Bonus zum Termin), klein „Mit deinem gebuchten Termin automatisch im Lostopf.“, Du-Form); Terminseite: Knopf „Termin wählen & gewinnen“, Schritte „Termin wählen · Per E-Mail bestätigen · Automatisch im Lostopf“, Bestätigung „Sie sind jetzt im Lostopf“. Arzt-/Zahnarzt-Anzeigen nennen im Kicker und in der Überschrift immer die Behandlung. Häkchen „erst Beratung“ ist raus: Beratung = eigene Leistung; läuft ein Gewinnspiel, sind die 3 Gewinnspiel-Anzeigen die Anzeigen des Studios. **Im Verkaufsgespräch** werden die **3 stärksten Leistungen** (Haupteinnahmequellen) gewählt (Formular Kasten 3b, Spalte „Gewinnspiel Leistungen“): je Leistung ein Hauptgewinn mit eigener Anzeige und eigenem Foto (foto-5/6/7), Terminseite mit dieser Leistung vorausgewählt; Zusatzgewinne darunter; später rotieren über „Kundendaten ändern“. Neukundenangebot ist wieder **freiwillig**. Bis zu 8 Fotos je Studio (foto-5/6/7 = 1./2./3. Top-Leistung, foto-4 Online, foto-8 Geschenk/Studio). **Saison-Fassungen (30.11.2026):** `SAISON` in module.py (`weihnachten`, `neujahr`): gleiches Gewinnspiel, Kicker/Nutzen-Zeile/Farbe/Anzeigentext saisonal; setzen mit `"saison"` im Text für Claude oder `kunde-anlegen.py … --saison weihnachten`. **Akquise-Sprint 12.12.2026–10.1.2027** (Nutzer allein, Urlaub): Plan-Tool als Artifact https://claude.ai/artifact/CzvzbtciYdkhsmxgnxntqR (Tagesaufgaben, Strichliste in db `tage/<datum>`, Lektionen mit Videos, Skripte, Weihnachts-Ads); bis ca. 17.12. Weihnachts-Gewinnspiel verkaufen, danach Neujahrs-Gewinnspiel ab 2.1. **Neue Kampagnen jederzeit:** `vorlagen/werkzeuge/kampagne-neu.py <kürzel> <kampagne.json>` (Claude schreibt die JSON aus dem Wunsch des Nutzers, Regel-Prüfung eingebaut) → `kunden/<kürzel>/kampagnen/<name>/`. **Version 2 seit 20.11.2026:** Online-Terminbuchung statt Rückruf. **Ein Studio, eine Behandlung** aus dem
Baukasten `nischen/beauty/vorlagen/module.py` (Laser · Permanent Make-up · Faltenbehandlung · Bleaching): Werberegeln
(Schalter `regeln`), Seitentexte, Anzeigen, Vorschläge zur Vorbereitung, Google-Texte, Annahmen.
**Nutzer-Vorgaben (20.11.2026, nach gescheitertem Probelauf 1):** einfach, automatisch, keine Handarbeit in Tabellen,
kein Hin-und-her zwischen Dateien, richtige Reihenfolge ohne Blocker. **Leistungen nie vorgeben:** Das Studio nennt
seine eigenen Leistungen im Gespräch (Name | Minuten | Preis), **jede ist online buchbar** (keine Unterscheidung
Beratung/Behandlung mehr). **Der Ablauf steht in `nischen/beauty/ANLEITUNG.md`.**
**Kein Steckbrief/Excel mehr.** Alles läuft über die **Beauty-Zentrale** `nischen/beauty/zentrale/` (Google-Tabelle +
`Code.gs`, getrennt von der PV-Zentrale): (1) **Formular „Neuer Kunde“** (Lesezeichen, im Gespräch ausfüllen) prüft
Behandler/Qualifikation, schlägt das Budget vor, legt den Kunden an, füllt die Vereinbarung aus, legt einen
Fotos-Ordner in Drive an, schickt die Willkommens-Mail. (2) **Schritte-Seite des Studios** (Link per Mail): Vereinbarung
per Klick annehmen (Name+Zeit im Blatt „Verträge“, Kopie per Mail, Onboarding-Rechnung als PDF), Impressum/Datenschutz,
Behandler, Vorbereitung freigeben, Fotos-Upload, Kalender-Freigabe mit Live-Prüfung, **Meta: Studio lädt nur ein** (Portfolio anlegen +
eure Facebook-E-Mail „Volle Kontrolle“; ihr richtet Seite, Werbekonto, Pixel, Partnerzugriff im Portfolio des Studios ein, Team-Seite
„Meta einrichten“ → „Meta fertig“ → Studio bekommt Mail „Karte hinterlegen“ mit direktem Link zur Zahlungsseite). Erinnerungen alle 2 Werktage (max. 3, dann „bitte anrufen“ an den Betreuer), Mail „alles da“ mit
**„Text für Claude“** (JSON). (3) **Team-Seite** je Studio + Übersicht (Lesezeichen): Pixel-ID und Google-Conversion
(wirken sofort, Seite holt sie per `?a=mess`), „Jetzt live schalten“ (Mail „Ihre Werbung läuft“), Monatsreport mit
Werbekosten senden, Rechnung „Bezahlt“, Pausieren. Rechnungen Monatsgebühr am 1. automatisch als PDF (wenn IBAN,
Steuernr., Anschrift in den Einstellungen). Rückruf-Wünsche gehen direkt an die Zentrale (keine Netlify-Formulare).
**Claude-Schritt:** `vorlagen/werkzeuge/kunde-anlegen.py <text-fuer-claude.json> [fotos|ordner|zip]` → `kunden/<kürzel>/`
(`seite/` inkl. `seite/anzeigen/vorschau.html` für die Freigabe, `anzeigen/`, **`kampagnen.html` = Kampagnen-Assistent** mit
Häkchen und Kopieren-Knöpfen, `kampagnen.md`, `LIES-MICH.md`) → **`netlify-hochladen.py <kürzel>`** stellt die Seite selbst
online (Netlify-Zugangsschlüssel liegt im Proxy der Cloud-Umgebung „business“, nie im Repo; 15 Credits pro Fassung) →
`werkzeuge/clickculture-ordner-bauen.py --kunde <kürzel>`. Danach: Team-Seite „Studio um Freigabe bitten“ → das Studio
sieht Seite und Anzeigen auf seiner Schritte-Seite, „Passt so“ oder Änderungswunsch (Mail an den Betreuer).
Montags bekommt jedes Studio, das live ist, einen **Wochenbericht** (neue Termine, erschienen, gekauft, diese Woche).
Pro Studio eine eigene statische Seite (Anzeigen-Prüfer, geteilter Domain-Ruf; Recherche `research_notes/Beauty Ablauf neu gedacht/`).
**`zentrale-bauen.py` schreibt den Baustein in `Code.gs`** (MODULE aus module.py, VEREINBARUNG aus `texte/vereinbarung.md`)
und baut die Tabelle; nach Änderungen an module.py/Vereinbarung immer ausführen. **Nach jeder Änderung beide Tests:**
`node nischen/beauty/zentrale/test/test.js` (211) und `node nischen/beauty/zentrale/test/seiten-test.js` (20).
Neuer Code in einer laufenden Zentrale: ersetzen, **„Neue Version“ bereitstellen**, dann „1 · Einrichten“ (ergänzt
Spalten/Blätter selbst). **Google Ads (Recherche 20.11.):** Studio legt sein Konto selbst an („Zum Expertenmodus
wechseln“ → „Konto ohne Kampagne erstellen“), Agentur verknüpft vom Verwaltungskonto, Studio nimmt an; nie im
Verwaltungskonto anlegen (Assistent-Falle, „ohne Kampagne“ erst ab 1.000 $ Ausgaben). Passkey gilt erst nach 48 h.
**Meta:** Studio braucht ein echtes Facebook-Profil, eigenes Portfolio, eigenes Werbekonto (Berlin/EUR, eigene Karte,
Werbetreibender und Zahler = Studio), Partnerzugriff mit Business-ID; Agentur „Personen zuweisen“. Klickwege: `hilfe-einrichten.md`.
**Fake-Schutz:** Bot- und Zeit-Falle, Name/Telefon/E-Mail (Wegwerf, DNS), Sperrliste + „Fake melden“, ein offener Termin
pro Person, Flut-Schutz. Meta „Lead“ und Google-Conversion **nur auf `bestaetigen.html`**.
**Harte Regeln (Recherche Nov. 2026, `modul-beauty.md`):** Faltenbehandlung nur Ärzte (Hyaluron auch Heilpraktiker),
nie „Botox“ (Formular lehnt es ab), kein Vorher/Nachher, keine Verlosung/Rabatte, kein „kostenlos“ (OLG Frankfurt 6 U 60/26),
erst Beratung; Bleaching nur Zahnarztpraxen, sachlich; Laser nur mit NiSV-Fachkunde, „dauerhaft“ nie ohne Hinweis auf
Sitzungen; alle: Meta 18+, Häkchen „mindestens 18“, Art.-9-Einwilligung, keine Gesundheitsfragen im Formular. Keine
Kaltanrufe bei Praxen (BVerwG). Vier erfundene Beispielstudios (`beispiele-bauen.py`, aus `daten.json`) liegen im Repo,
echte nie (`.gitignore`). **Allein (seit 29.11.2026, kein Geschäftspartner mehr):** alles läuft über den Nutzer und die Geschäfts-E-Mail;
„Wer ist im Team?“ bleibt leer (Mehr-Betreuer-Funktion ist im Code erhalten, aber ungenutzt). Mail-Grenze: kostenloses Google-Konto ~100 Mails/Tag, ab 4–5 Studios Workspace. Offen:
Vereinbarung anwaltlich prüfen, Meta-Werbebibliothek von Hand, Meta „Gesundheit und Wellness“ beim ersten Studio prüfen.
Recherche: `research_notes/Beauty …/`, Bericht `reports/Beauty Nischen Profitabilität Deutschland.md`.

**Photovoltaik (pausiert seit 20.11.2026, Grund: laut Kontakt aus der PV-Branche laufen Meta/Google dort schwach):** Grundlage ist das nischenneutrale Betriebshandbuch (Claude-Doc,
https://claude.ai/artifact/7DSh95Hfrp17kLRnNLXftN) und `modul-photovoltaik.md`.
**Der Ablauf steht in `nischen/photovoltaik/ANLEITUNG.md`** (Vorbereiten + 8 Schritte in der
Reihenfolge, wie man an den Kunden rangeht; einfache Sprache). Sie ist die eine
Ablaufbeschreibung: Finder-Ordner, Kunden-README, Checkliste der Zentrale, Verkaufsskript und
`hilfe-einrichten.md` folgen ihren Schritten und Namen; bei Änderungen alle zusammen nachziehen.
Nutzer-Vorgabe: einfachster Start, alles in Reihenfolge, Überschriften sagen, worauf man klickt;
drin ist alles, was einfache, sichere Abläufe garantiert, raus, was nichts bringt.
**Drei Teile:** (1) **Steckbrief** `vorlagen/tabellen/01-steckbrief.xlsx` — Quelle für alles pro Kunde,
prüft selbst ob der Kunde passt, schlägt das Budget vor; Blatt „Deine Daten“ füllt der Nutzer einmal
in der Vorlage aus (ohne IBAN/Steuernr.). Neues Feld nur, wenn eine Vorlage es nutzt.
(2) **`kunde-anlegen.py <steckbrief> [fotos…]`** → `kunden/<kürzel>/`, dann
`werkzeuge/clickculture-ordner-bauen.py --kunde <kürzel> <ziel>` → ZIP mit sprechenden Namen
(0 Übersicht … 11 Teilnahmebedingungen) an den Nutzer. Fotos werden zugeordnet, gedreht, auf 1.600 px
verkleinert (auch HEIC). Seitenadresse = `https://<kürzel>.netlify.app`, Formulare tragen das
versteckte Feld `kunde`. (3) **Die Zentrale** `zentrale/` — Google-Tabelle + Apps Script (`Code.gs`),
kostenlos, beim Nutzer in Google: Netlify-Webhook → Anfrage-Mail an den Kunden mit Knöpfen
(Zurückgerufen …, mit Bestätigungsseite gegen Link-Scanner), Erinnerung nach 60 Geschäftsminuten,
Montags-Mail mit Stand-Knöpfen, „Erster Auftrag“, 1. des Monats Werbekosten/Rechnungen, 3. des Monats
Report-Entwürfe in Gmail, Verlosungsziehung, Akquise-Liste, Checkliste-Spalte je Kunde. Spaltennamen in
`zentrale-bauen.py` und `Code.gs` müssen zusammenpassen; **nach jeder Änderung `node zentrale/test/test.js`**
(baut Google nach, spielt alle Abläufe durch). Einrichtung: `zentrale/EINRICHTEN.md`.
**Probelauf 1 (18.11.2026, fiktiver Kunde „Garten GmbH“) bestanden;** Learnings eingearbeitet: Meta-Klickweg
in `kampagnen.md` genau in der Reihenfolge der Oberfläche (Nov. 2026), `hilfe-vorbereiten.md` (Seite,
Portfolio, Business-ID, Konten, deine Daten an zwei Stellen), `hilfe-einrichten.md` (Partnerzugriff
annehmen, Netlify-Wege, Webhook mit `?key=`, „Events testen“, Seite löschen). Probelauf 2 folgt.
**Google Ads (19.11.2026, live durchgeklickt bis zur Conversion):** Verwaltungskonto → Kundenkonto darunter
→ Conversion „Lead-Formular senden“ (Wert 1 €, „keinen Wert“ gibt es nicht mehr) → den Wert `AW-ID/Label`
holt man im Tag Manager, der sich über „Verwalten → Einrichten“ öffnet (nichts senden). Klickweg in
`kampagnen.md`; die Kampagnen-Bildschirme ab „Gebote“ sind noch ungeprüft (Google hing mit VPN). Der Kunde
bekommt mit der Willkommens-Mail die **Zugänge-Anleitung** (`texte/zugaenge-anleitung.md`, Finder „4b“): Meta
und Google Klick für Klick auch ohne bestehende Konten. Probelauf „wie echt“: jemand spielt den Kunden
(eigene E-Mail, Konten, Karte), nur Veröffentlichen/Aktivieren entfällt. Livegang nur mit Impressum- und
Datenschutz-Link des Kunden; seine Datenschutzerklärung muss Netlify, Meta-Pixel und Google Ads nennen.
**Repo ist öffentlich:** echte Kundenordner (gitignored), Anfragen, IBAN nie ins Repo; nur der fiktive
Probekunde liegt drin. Netlify kostenlos (300 Credits) war schon nach zwei Testkunden leer → ab dem
ersten echten Kunden Tarif „Personal“ (ca. 9 $/Monat).
**Budgetregel PV (Nutzer, nach Rat eines befreundeten Agenturinhabers): Werbebudget ≈
Auftragswert ÷ 5, Start mit 3.000 €/Monat, nicht unter 2.500 €**, 70 % Meta / 30 % Google. Das
braucht ca. 5–6 freie Beratungstermine pro Woche; der Steckbrief prüft die Kapazität mit.
Gilt für PV, nicht für Kfz (dort 300–900 €).
Textvorlagen mit `{{feld}}`-Platzhaltern (`texte/`), Anzeigen- und Danke-Vorlage, Assets.
Bedingte Blöcke `<!--VERLOSUNG-->`, `<!--BEWERTUNGEN-->`, `<!--VORHERNACHHER-->`: Bewertungen und
Vorher/Nachher erscheinen nur mit echtem Material, „eigene Montageteams“ nur bei Steckbrief = Ja.
Impressum/Datenschutz der Seiten verlinken auf die Webseite des Kunden.
`vorlagen/werkzeuge/kunde-anlegen.py <steckbrief.xlsx>` erzeugt `kunden/<betrieb>/` komplett
(Dokumente, Anzeigen-PNGs, Landingpages, Zentrale-Zeile, README). **Nie erzeugte Dateien von
Hand ändern** — Steckbrief, Vorlage oder Werkzeug ändern und neu erzeugen; `fotos/` bleibt erhalten. Leere Steckbrief-Felder erscheinen als `[Feldname]`, nichts
wird erfunden. `tabellen-bauen.py` baut den leeren Steckbrief neu.
`kunden/muster-solartechnik/` ist der **fiktive** Probekunde, vom System erzeugt (Ort/Adresse/Telefon
bewusst leer). Preise dort nur Vorschlag (850 € / 1.500 €/Monat), nicht entschieden; Budget 3.000 € nach Budgetregel.
**Nicht standortgebunden:** PV-Kunden in ganz Deutschland (Verkauf per Telefon/Video); die Werbung
jedes Kunden läuft in seinem Einzugsgebiet. **Harte Regel des Nutzers: Kein Pfullendorf und kein
anderer fester Ort im PV-Material**; Anzeigen nennen gar keinen Ort („Fachbetrieb in Ihrer Region“).
**Anzeigen-Standard (vom Nutzer festgelegt):** Solardach-Foto oben, darunter Angebot groß, ein Satz,
Faktenzeile, CTA-Zeile, eine Schrift, keine Verläufe/Icons/Glow. **Zwei Kampagnenarten (Nutzer-Entscheidung):**
(1) **Dauerkampagne kostenlose Wirtschaftlichkeitsprüfung** — 5 Anzeigen, die das Ergebnis zeigen
(Vorher/Nachher-Kosten, Abschlag, Prüfung, 60-Sekunden-Rechner, 20 Jahre), **die Prüfung gibt es
sichtbar erst nach der Eintragung** (Schrittleiste „eintragen → wir rechnen → Ergebnis“); Landingpages
`wirtschaftlichkeit.html` und `rechner.html`; Zahlen nur als gekennzeichnete Beispielrechnung aus
`vorlagen/rechengrundlage.json` (einzige Quelle, jährlich prüfen). (2) **Saisonaktion Verlosungen,
nur 2–3 × im Jahr** (Steckbrief „Verlosung gerade aktiv?“): ein kostenloses Solarmodul · 3 × 20 %
Rabatt · 3 Stromspeicher, jeweils zur ersten Bestellung (nicht für alle), je eine Landingpage.
Eine „Dach-Analyse“ wird nicht beworben. **githack zwischenspeichert alte Versionen** (sogar gelöschte Dateien):
Öffnen-Links tragen `?v=N`, nach Änderungen N hochzählen. PV-Seiten laden keine Google Fonts und setzen
das Pixel erst nach Zustimmung; die Kfz-Vorlage tut beides noch nicht und sollte nachgezogen werden.

**Warum gewechselt:** Vor-Ort-Besuche bei Küchenstudios im Juli 2026 zeigten verhaltene Resonanz.
Kfz-Betriebe sind zahlreicher, Werbung gegenüber offener, fast immer inhabergeführt — und der erste
Auftrag kommt in Tagen statt Monaten (schnelleres Geld). Der Trade-off ist der kleinere Ticketwert
und damit die kleinere Fee. Details: `nischen/autowerkstaetten/businessplan.md`.

**Die Küchen-Nische nicht löschen** — sie ist reaktivierbar, falls der Nutzer sie wieder aufgreift.

---

## Kfz-Betriebe (zurückgestellt seit 20.11.2026, vollständig erhalten)

**Zielgruppe:** Autowerkstätten, Aufbereiter/Detailer, Folierer, Karosseriebauer, Reifenhändler.
Inhabergeführt, 1–8 Mitarbeiter, schwacher Digitalauftritt bei gutem Google-Profil.

### Die zentrale Mechanik: Service egal, Ticketwert nicht

Der Nutzer hat entschieden: **jeder Betrieb bekommt seine eigene Leistung beworben.** Damit das
nicht zum Bauchladen wird, gilt:

> **LP-Skelett und Ad-Skelett sind über alle Kunden identisch. Getauscht wird nur ein Service-Modul.**

7 fertige Module in `nischen/autowerkstaetten/service-module.md` (Aufbereitung/Keramik · Folierung/PPF ·
Smart Repair · Räder & Reifen · Karosserie · Nachrüstung · Inspektion/TÜV). Jedes bringt Ticketspanne,
Gratis-Anker-Offer, Anzeigentexte, LP-Headline, Formularoptionen, Budget-Richtwert und Video-Hook mit.

**Harte Leitplanke:** Nur Leistungen ab **~300 € pro Auftrag** bewerben. Ein Lead kostet 25–55 € —
ein Ölwechsel für 80 € kann das nie tragen. Bietet ein Betrieb nur Kleinteiliges an, wird er kein Kunde.

### Preis-/Garantie-Modell

**Onboarding 700 €** einmalig (Geld-zurück-Garantie: keine echten Anfragen in 30 Tagen → zurück)
+ **Retainer 999 €/Monat**, Betreuung ab Start, **Gebühr erst ab dem ersten vermittelten Auftrag**
+ **Werbebudget 300–900 €/Monat**, zahlt der Kunde direkt an Meta/Google (Höhe nach seiner Kapazität).
**Jederzeit kündbar.** Details: `nischen/autowerkstaetten/geschaeftsmodell.md`.

### Was Erfolg oder Misserfolg entscheidet

1. **Vorher/Nachher-Bildmaterial vom Kunden** — stärkstes Trust-Element der Branche, kritischster
   Onboarding-Schritt. Ohne echtes Material ist die Kampagne halb so stark.
2. **Kapazität vor dem Abschluss prüfen** — Playbook-Filter 5. Ein Betrieb, der die Anfragen nicht
   abarbeiten kann, kündigt trotz guter Werbung. Häufigster vermeidbarer Verlust.
3. **Speed-to-Lead** — Rückruf unter 1 Stunde. Größter Einzelhebel, größer als jeder Anzeigentext.

Region: Pfullendorf / Landkreis Sigmaringen + Umland. Zielradius je Kampagne **max. ~25 km**.

---

## Was automatisiert/vom System läuft vs. was nur der Nutzer selbst tut

- **System/Claude:** Landingpages + Creatives + Ad-Copy (Struktur wiederverwenden), Service-Module
  pflegen, CRM-Snapshot & n8n-Automationen, Tracking-Setup, Reports, Lead-Recherche, Doku/Wissen pflegen.
- **Nur der Nutzer selbst:** Verkaufsgespräche **vor Ort** (persönlich reingehen)/Vertragsabschluss,
  Vertrauen aufbauen, Meta-/Zahlungs-Konten verifizieren, Entscheidungen zu Budget/Preisen.

## Struktur dieses Repos

- `README.md` — **Start-/Übersichtsseite** mit klickbaren Links zu den fertigen Seiten. Erste Anlaufstelle.
- `CLAUDE.md` — diese Übersicht. Bei jeder größeren Entscheidung aktuell halten.
- `werkzeuge/clickculture-ordner-bauen.py` — baut den **Finder-Ordner „Clickculture“** (Texte als
  Word, Tabellen, Seiten) samt ZIP für den Nutzer; `--kunde <kürzel>` exportiert einen Kunden einzeln
  (Beauty, sonst PV). **Beauty vorne:** 00 START HIER + 00 Anleitung · 01 Einmal vorbereiten (Beauty-Zentrale) ·
  02 Studios finden · 03 Beispiele zum Zeigen · 04 Kundenordner von Claude · 05 Hilfe (Meta, Google, Netlify) · 06 Hintergrund ·
  07 Andere Nischen (darin **Photovoltaik (pausiert)** vollständig, Kfz, Küchen, Chinatown). Nach Änderungen neu bauen und dem Nutzer schicken.
- `zentrale/` — die Zentrale (siehe Photovoltaik): `Code.gs`, `zentrale-bauen.py`, `EINRICHTEN.md`, `test/`.

### `nischen/beauty/` — aktiver Fokus
- `README.md` (Übersicht mit Öffnen-Links) · `ANLEITUNG.md` (der Ablauf) · `modul-beauty.md` (Regeln, Zahlen, Quellen) · `hilfe-einrichten.md` (Meta, Google, Netlify mit dem Studio)
- `vorlagen/` — `module.py` (Baukasten), `texte/` (vereinbarung, kampagnen, Akquise, `_kunden-readme`), `landingpage/` (termin, danke, bestaetigen, absagen, rueckruf-danke, verlosung + seite.css, buchung.js, messung.js), `anzeigen/`, `assets/` (Fonts, Platzhalterfotos je Modul), `werkzeuge/` (kunde-anlegen, beispiele-bauen, creatives-rendern), `LIES-MICH.md`
- `zentrale/` — `Code.gs` (mit Baustein), `zentrale-bauen.py`, `EINRICHTEN.md`, `test/test.js`, `test/seiten-test.js`
- `kunden/` — vier erfundene Beispielstudios (echte Kunden gitignored)

### `nischen/autowerkstaetten/` — zurückgestellt
- `README.md` — Einstieg in die Nische
- `businessplan.md` — der komplette Plan (Positionierung, Angebot, Zahlen, Zeitplan, Risiken)
- `geschaeftsmodell.md` — Preise, 7k-Rückrechnung, Weg zu 10k/Monat
- `nische.md` — 5-Punkte-Filter auf Kfz, Leitplanke „Service egal, Ticketwert nicht", Zielkunden-Profil
- `service-module.md` — **der Baukasten**, 7 Module mit Offer + Ad-Copy + LP-Texten
- `recherche-landingpages.md` — Marktrecherche mit Quellen: was in der Branche konvertiert
- `akquise/` — `verkaufsskript.md` (Vor-Ort + die 2 entscheidenden Fragen), `angebot-vertrag.md`,
  `onboarding-email.md`, `klienten-leads.csv`, `fahrplan-erster-umsatz.md`
- `seiten/` — `pitch/index.html` (iPad-Verkaufsseite, **Bilder eingebettet → offline nutzbar**),
  `landingpage/` (`index.html` + `danke.html` + README)

### `nischen/kuechenstudios/` — zurückgestellt
Vollständig erhalten: `geschaeftsmodell.md`, `nische.md`, `offer-und-ads.md`, `ad-copy.md`,
`akquise/` (inkl. Leads + Besuchs-Reihenfolge), `seiten/` (Pitch, Landingpage Küche/Bad, Beispiele).
Preise dort: 850 € / 1.500 € — **nicht mit der Kfz-Nische verwechseln.**

### `nischen/tagwerk/` — Demo-Webseite (erfundene Kaffeemarke)
Gehört zum **Webseitenbau**, nicht zur Agentur. Scroll-Film-Seite nach `10k-websites`:
`seite/` (index.html + assets, nur das geht online), `vorschau/tagwerk-komplett.html` (alles
eingebettet, für den Öffnen-Knopf), `tools/vorschau-bauen.py`, `arbeitsdateien/`, `design-paket.md`.
Nach jeder Änderung an `seite/` die Vorschau neu bauen.

### `nischen/alex-aussenanlagen/` — Webseite für Alex Stadelmann (Pfullendorf)
Gehört zum **Webseitenbau**, nicht zur Agentur. Echtes Unternehmen: Garten- und Außenanlagen,
Bagger- und Erdarbeiten, Pflaster. Aufbau: `seite/`, `arbeitsdateien/`, `design-paket.md`.

**Kein Scroll-Film.** Der Nutzer hat die Scroll-Animation abbestellt, die Seite ist jetzt eine
normale Verkaufsseite: Hero mit Angebot über der Kante, Vertrauensleiste, Leistungen, der Unterbau
als Argument samt Regler zum Anfassen, Ablauf, Fragen, Formular. Alles trichtert auf `#termin`.
Die alte Bildfolge liegt in der Git-Geschichte.

**Hier keine `vorschau/`:** Der Öffnen-Knopf zeigt direkt auf `seite/index.html` über githack,
also auf genau das, was online ginge. Tagwerk und Chinatown behalten ihre Vorschauen.

**Weil das Unternehmen echt ist, wurde nichts erfunden:** keine Kundenstimmen, keine Preise, keine
Kontaktdaten. Diese Stellen sind sichtbare Platzhalter. Vor dem Livegang fehlen noch Telefon,
E-Mail, Impressum und Datenschutz sowie echte Fotos.

### `nischen/wakepark-pfullendorf/` — Webseite für den Wakepark Pfullendorf
Gehört zum **Webseitenbau**, nicht zur Agentur. Wasserskianlage am Seepark Linzgau, Ziel der
Seite sind Buchungen und Kursanfragen. Aufbau: `seite/` (index.html + assets, nur das geht
online), `arbeitsdateien/rohmaterial/` samt `HERKUNFT.md`, `design-paket.md`, `README.md`.

**Kein Scroll-Film, keine KI-Bilder auf der Seite.** Der Nutzer hat ausdrücklich nur den Auftrag
aus dem Chat gelten lassen: eine hochwertige Webseite mit starker Typografie, klarer Führung,
CTAs, Social Proof, Leistungen, Vorteilen, FAQ und starkem Abschluss. Die Fotos sind echt und
stammen vom Park, die Farben kommen aus dem Wappen des Parks (Braun, Sonnenuntergang-Amber,
Creme, dazu das Türkis des Sees).

**Weil das Unternehmen echt ist, wurde nichts erfunden:** keine Kundenstimmen (drei sichtbar
markierte Platzhalter), keine Zeitkarten-Preise. Vor dem Livegang fehlen Impressum, Datenschutz,
echte Gästestimmen und die Freigabe der Bildrechte. Ein Foto stammt von cablemekka.com, nicht
vom Park. **Keine `vorschau/`:** der Öffnen-Knopf zeigt über githack direkt auf `seite/index.html`.

Schriften liegen selbst gehostet unter `seite/assets/fonts/`, es geht kein Aufruf zu Google
Fonts raus. Das ist Absicht und darf nicht auf ein CDN zurückgedreht werden.

### `nischen/chinatown/` — Einzelkunde China Restaurant Chinatown
Liegt bewusst unter `nischen/`, weil der Nutzer dort sucht — inhaltlich ist es **keine Nische**,
sondern ein Gastro-Einzelauftrag. **Nicht mit dem Kfz-Angebot oder dessen Preisen vermischen.**
- `README.md` — Übersicht mit Öffnen-Buttons (erste Anlaufstelle)
- `flyer/` — druckfertiger DIN-A4-Faltflyer (Wickelfalz), PDF, Winkekatze, Drache, Skripte
- `webseite/` — statische Seite (Start, Speisekarte, Kontakt, Impressum, Datenschutz), Vercel-fertig
- `vorschau/` — selbstenthaltende Dateien hinter den Öffnen-Links, erzeugt von `tools/vorschau-bauen.py`

**Eine Quelle für die Speisekarte:** `webseite/tools/speisekarte-uebernehmen.py` überträgt Gerichte
und Preise aus `flyer/faltflyer.html`. Preise nur im Flyer pflegen, nie direkt in der Webseite.

### `entwicklung/` — persönliches 6-Monats-Programm (kein Geschäft)
- `README.md` — Einstieg · `wie-es-funktioniert.md` — einmal lesen, dann ist alles klar (mit Glossar) · `26-wochen-plan.md` — das Arbeitsdokument
- `monate/` — `00-vorbereitung.md` (Countdown bis 1.10.) bis `06-maerz.md`
- `werkzeuge/` — `tagesprotokoll.md`, `sonntag-im-zug.md`, `trennung.md`, `nein-sagen.md`,
  `menschen-lesen.md`, `gespraeche-fuehren.md`, `standards.md`, `selbsttest.md`,
  `leseplan.md`, `koerper.md`, `mit-claude-arbeiten.md`
- `drucksachen/taschenkarten.html` — 8 Karten zum Ausdrucken (Kaserne, ohne Handy nutzbar)
- `forschung/quellen.md` — Belege mit Links, plus „was NICHT belegt ist"

### `videoschnitt/` — Videos per Code (Werkzeug, nicht Nische)
**Für den Videoschnitt gilt `.claude/skills/videoschnitt/SKILL.md` plus seine `references/`.**
Der Nutzer schickt Rohmaterial, Claude liefert ein fertiges Video — Kurzvideo, Vlog oder
Werbeclip. Der Skill regelt den Ablauf, das Handwerk (Reiz alle 3 s, Perspektivwechsel auf
jedem Schnitt, Hook in den ersten 3 s, Ton auf jedem Schnitt) und vor allem die **Abnahme**:
Nach jedem Rendern Einzelbilder ziehen und ansehen, zehn Punkte prüfen, erst dann abliefern.
Nie ein Video abliefern, das nicht angeschaut wurde.

Werkzeug für beide Geschäfte: Kurzvideos aus einer Aufnahme (Reels/TikTok) und Werbeclips für
Meta/Google. Ein Befehl macht alles — `npm run schneiden -- public/roh.mp4`: Ton abtippen
(Whisper, deutsch), Sprechpausen automatisch rausschneiden, Punch-in-Zooms setzen, Wort-Untertitel
einblenden, Motion Graphics setzen, Farblook legen, Soundeffekte setzen, MP4 rendern.
Handyvideos vom iPhone werden richtig gedreht. Dazu **Vlog-Modus** (mehrere Clips,
echte Übergänge, Musik, Ortskarten), **acht Farblooks** (`src/looks.ts`) und **sieben
selbst gebaute Soundeffekte** (`public/klang/`, erzeugt von `werkzeuge/klaenge-bauen.py` —
keine Stock-Bibliothek). Technik: [Remotion](https://www.remotion.dev), kostenlos in unserer Größe.

**Die Machart beruht auf Recherche:** `videoschnitt/forschung/virale-videos.md` hält fest, was
belegt ist (sichere Zonen, −14 LUFS, Marke nach hinten — Meta-Zahlen) und was **nicht** belegt ist
(alle Prozentzahlen zu Untertitel-Stilen, Textanimationen, Fortschrittsbalken). Daraus umgesetzt:
Sicherheitsrahmen für alle Texte (`RAHMEN=1` zum Prüfen), Tempo-Voreinstellungen (`TEMPO=`),
Füllwörter raus, Zahlen in Untertiteln hervorgehoben, Schleifen-Ende (`SCHLEIFE=an`), Warnung
bei fehlendem Hook. Die Machart ist bewusst **einstellbar**, nicht festgeschraubt.

Nachgebessert wird in `projekt/src/daten/schnittplan.json` (Zeiten, Zooms, Texte) — ein neuer
Lauf überschreibt die Datei aber. **Videodateien kommen nicht ins Repo.** Schriften selbst
gehostet, kein Google-Fonts-Aufruf. Der Werbeclip zeigt **sichtbare Platzhalter** statt
erfundener Vorher/Nachher-Fotos — echte Fotos des Betriebs gehören da rein.
Das Claude-Plugin für Remotion ist **nicht nötig**, das Projekt läuft ohne.
Einstieg: `videoschnitt/README.md`.

### `anleitungen/` — gemeinsam, nischenneutral
`meta-konto-einrichten.md`, `meta-anzeige-einrichten.md`, `landingpage-hosten.md`,
`ghl-n8n-aufbau.md` + `n8n/`, `tech-stack.md`, `klienten-journey.md`

### `grundlagen/` — gemeinsam, nischenneutral
- `agentur-playbook.md` — **Master-Playbook (Grundlage, nicht ändern außer auf Ansage).**
- `so-funktioniert-alles.md` — Einsteiger-Überblick + Glossar
- `wissen/` — Lern-System (`creatives.md`, `onboarding.md`, `tech.md`): Learnings festhalten,
  damit keine Fehler doppelt passieren.

`.agents/skills` + `.claude/skills` — installierte Skills: Design-Skills (impeccable, taste-skill)
und **`10k-websites`** (unverändert, maßgeblich für den Webseitenbau, siehe oben).

## Prinzipien (aus dem Playbook — immer beachten)

1. **Skalierbar ab Tag 1** — nichts pro Klient hardcoden. Jede Lösung muss für 100 Klienten parallel
   funktionieren. Deshalb: ein LP-File + Service-Module statt einer Seite pro Kunde.
2. **Auftrags-Tracking = Geschäftsgrundlage** — ohne lückenlose Erfassung kein Report-Beweis und
   kein sauberer Abrechnungsstart.
3. **Wiederholung schlägt Kreativität** — dieselben Strukturen dauerhaft, nur in Variationen testen.
   Erst ab 20–50 Ergebnissen bewerten.
4. **Onboarding standardisieren** — der Engpass ist nie die Werbung, sondern das Onboarding.
   Ziel: neuer Kunde in **Stunden** live, nicht in Tagen.
5. **Kapazität & Speed-to-Lead** — Leads sind wertlos, wenn der Klient langsam reagiert.
6. **Wissens-System pflegen** — Learnings nach `grundlagen/wissen/` schreiben (nicht nur im Chat).

## Aktueller Stand

**Strategie (Nutzer, 23.11.2026), in dieser Reihenfolge:**
1. **Jetzt:** Kosmetikstudios, Wimpern/Brauen/Nägel, PMU, Laser (Kosmetik mit NiSV) mit **Gewinnspiel-Anzeigen** und Provision.
   Erster Kunde: Kate Cosmetics (der Nutzer geht selbst hin). Ziel: Ergebnisse messen und **Rezensionen/Fallbeispiele sammeln**.
2. **Danach:** höherpreisige Nischen (Faltenbehandlung/Hyaluron, Bleaching) mit **sachlichen Anzeigen ohne Gewinnspiel**
   (HWG/Berufsordnung). Dort voraussichtlich **feste Monatsgebühr statt Provision** (Ärzte dürfen nicht pro Patient zahlen,
   § 31 MBO-Ä; vorher Medizinrecht-Anwalt fragen).
3. **Später:** mit den gesammelten Rezensionen zurück zu **Photovoltaik** (höhere Preise durchsetzbar).

**Beauty ist aktiver Fokus (seit 20.11.2026), Version 2 fertig gebaut (20.11.2026):** Formular „Neuer Kunde“,
Schritte-Seite fürs Studio, Team-Seite, automatische Mails/Erinnerungen/Rechnungen/Reports, Terminseite mit Online-Buchung
(211 + 20 Tests), Anzeigen, Finder-Ordner. **Beauty-Zentrale ist eingerichtet (Nutzer, 20.11.2026; läuft unter dem Geschäftskonto, „Wer ist im
Team?“ bleibt leer, alles geht an die Geschäfts-E-Mail).** **Nächster Schritt:** neuen Code in die Zentrale
(„Neue Version“ bereitstellen, „1 · Einrichten“), Einstellungen ausfüllen, Lesezeichen, dann Probelauf 2 wie echt
(jemand spielt das Studio, Kate Cosmetics über das Formular neu anlegen). Vorher Meta-Werbebibliothek
von Hand ansehen und Vorlagen der ersten Behandlung anwaltlich prüfen lassen.

Photovoltaik ist pausiert, Kfz und Küchen sind zurückgestellt. Alles bleibt vollständig erhalten, nichts löschen.
Der große Automatik-Überbau (GHL/n8n/CAPI) kommt erst ab ~10 Kunden.
