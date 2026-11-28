# Changelog – AMS2 Server Control

[English](CHANGELOG.md)

### v0.29 (28.11.2026)
- **Website-Sprache für Besucher:** oben neben den Designs der Umschalter **DE / EN** – das Tool erzeugt die Website-Daten dafür in beiden Sprachen. Beim ersten Besuch richtet sich die Seite nach der Sprache des Browsers (Deutsch → DE, alles andere → EN); eine eigene Wahl merkt sich der Browser
- Suchmaschinen und Link-Vorschau: Seitentitel und Beschreibung jetzt **zweisprachig** (»… Automobilista 2 Liga / League«, deutscher und englischer Satz)
- **Neuer Ehrenpreis »Früher Feierabend«:** wer am häufigsten ein laufendes Rennen verlässt (Top 3, auf der Statistik-Seite)
- **Eigenes Design:** Website → Allgemein → »Eigenes Design …«: Name für den Knopf, 5 Farben (Akzent, Überschriften, Text, Hintergrund, Kästen) mit Farbrad, Helligkeit, Farbcode und Schnellfarben, Live-Vorschau und Lesbarkeits-Prüfung. Vorlagen: TGC, **THC (Grün, »Tapes Hold Cars«)**, Blau, Rot, Lila. Grafiken der Website werden passend eingefärbt, **Werbebilder nicht**; Extras: Klebeband an den Überschriften, Hanfblatt im Kopfbild
- **Design-Auswahl:** »Design (Standard)« legt fest, was Besucher zuerst sehen (ohne Änderung **TGC**); neu »Zum Umschalten anbieten«: TGC · Dunkel · Hell · Eigenes – alles abwählbar, das Standard-Design ist immer dabei, nur eines an = kein Umschalter oben. **»Auto« entfällt**
- **»Dunkel« heißt jetzt »Blau«.** **Hintergrund** nur noch **Schwarz** oder **Asphalt** – der Asphalt passt sich dem Design an (TGC orange, Blau blau, Hell hell mit leuchtenden Punkten, eigenes Design in der Akzentfarbe); **»Funken aufleuchten lassen«** gilt jetzt für alle Designs. Carbon und grauer Asphalt entfallen (alte Einstellung → Asphalt)
- **Design Hell überarbeitet:** ruhiges Grau statt Weiß, dunklere Kästen, dunkle Fußzeile und dunkles Laufband, gelbe Schrift in dunklem Gold (lesbar), aktive Auswahl oben (Design, Sprache) dunkelgrau statt orange
- Korrektur Website: **Achievements** (Namen und Beschreibungen, auch auf der Fahrerkarte und in den News) erscheinen jetzt in der gewählten Sprache – vorher blieben sie in der Sprache des Tools
- Website-Fußzeile: Hinweis »Eigene Farben, Logo und Texte kommen mit v0.3« entfernt (eigene Farben gibt es jetzt)
- Korrektur Website: die Zeile über den Logos in der Fußzeile war im Design Hell kaum lesbar

### v0.28 (17.11.2026)
- **Echte Rennen:** Band über »Unsere Meister« mit dem nächsten großen echten Rennen (Countdown, Streckenumriss, Landschaftsbild, »Danach …«, wechselt durch bis zu 3 Rennen, »Bei uns: … – fahr mit!« bei eigenem Rennen auf derselben Strecke ±14 Tage). Termine kommen aus termine.json im GitHub-Repo (wird bei der Update-Suche geladen). Abschaltbar unter Website → Bereiche
- **Rennserien-Paket 1** (Klassiker): BMW M1 Procar 1979, Formel 1 1988, Formel 1 1991, Gruppe C 1989, FIA GT 1997/1998 (GT1) – echte Kalender mit historischen Layouts, Ersatzstrecken mit Grund
- Live-Liste: Fahrer, die da waren, bleiben grau als »Offline · zuletzt HH:MM« unten stehen (bis zum Neustart des Tools)
- Hinweis neben »Website im Internet« heißt jetzt »Webseite-Link« (statt »für den Discord-Link«)
- Website: Designs Dunkel und Hell im TGC-Aufbau (Inhalt im grauen Rahmen, Hintergrund außen) – bei Dunkel sind Wappen, Kopfbild und Fahrzeug-Silhouetten jetzt blau statt orange, bei Hell ist der Hintergrund ein ruhiges Hellgrau
- Website: Unter dem Server-Status stehen jetzt die **Infos zum laufenden Rennen** – Länge von Training, Quali und Rennen (vorbei = rot, läuft = grün) sowie Wetter und Uhrzeit im Spiel

### v0.27 (14.11.2026)
- Neu: **Chat-Menü `!menu`** im Spiel – privat, mit Zahlen: 1 Meine Statistik · 2 Rangliste (Mein Platz, Top 5 Saison, Top 5 Legenden) · 3 Nächstes Rennen · 4 Achievements · 5 Strecke & Rekord · 6 Links · 9 zurück · 0 schließen. Jeder Fahrer hat sein eigenes Menü, es schließt nach 60 Sekunden von selbst. Schalter unter Chat-Befehle
- `!help` zeigt jetzt zuerst den Hinweis auf `!menu`, dann die Kurzbefehle und `!nodata` / `!data`
- Neu: **22 neue Achievements** – Fotofinish, Grand Slam, Marathon, Ironman (2 h), Wetterfest, Weltenbummler, Streckenkenner, Veteran, Nachteule, Ewiger Zweiter, Kurzer Spaß, Saubere Saison, **Stammfahrer** (1/2/3/6 Monate jede Woche, eine Woche Pause erlaubt) – auch rückwirkend aus den gespeicherten Rennen
- Neu: das Addon zeichnet im Rennen **Startplatz, Führungsrunden, Boxenstopps und Track-Limits** auf. Damit zählen ab jetzt: Comeback, Überholkünstler, Start-Ziel-Sieg, Letzte-Runde-Held, Streckentreu, Durchfahrer
- Die 22 neuen Achievements haben **eigene Bilder** (aus ComfyUI)
- Neu: **Bilder für die Website** – das Kopfbild passt sich an (Nacht/Regen im Wechsel, Lagerfeuer-Bild vor Nordschleife-, 24h- und Rennen ab 2 Stunden, Siegerehrung eine Woche nach einer beendeten Meisterschaft); »Unsere Meister« steht vor einem Podest-Bild; das Ergebnisfenster hat oben jubelnde Silhouetten; der **Discord-Ergebnis-Post** zeigt ein großes Bild (nach dem letzten Meisterschaftsrennen die Siegerehrung) – nur mit »Website im Internet«
- Website: **»Nächstes Rennen«** wechselt jetzt alle 9 Sekunden durch die nächsten bis zu 5 Rennen (Termine aus dem Zeitplaner und die weiteren Rennen der laufenden Meisterschaft) – mit Punkten zum Umschalten, Countdown je Rennen, Pause beim Drüberfahren
- Website: Bild hinter **»Nächstes Rennen«** passt jetzt zu jedem Rennen – Nachtrennen auf der Nordschleife/24h/ab 2 Stunden mit Lagerfeuer, andere Nachtrennen mit Regen-Nacht, Tagrennen mit einem Tagbild
- Neu: **10 neue Website-News** zum Rennverlauf (nur Menschen, je Rennen höchstens 3): Drama in der letzten Runde (Sieg in der letzten Runde / Ausfall in Führung), Erstes Podium, Teilnehmerrekord, Blech statt Pokal (Platz 4 < 1 s hinter dem Podium), Aufholjagd (ab +5 Plätze), **Abrissbirne** (meiste Reparaturkosten, ab 20.000 €), Rivalen-Duell (3× in Folge direkt hintereinander), **Saubermann** (ohne Kratzer ins Ziel), Boxen-Dauergast (ab 3 Stopps), Abkürzungs-Experte (ab 10 Track-Limits). Der Schaden wird dafür ab jetzt je Rennen mitgeschrieben; Abrissbirne/Saubermann lassen sich unter Website → Allgemein abschalten. Klick öffnet das Rennen
- Korrektur: **»Nächstes Rennen«** – lange Streckennamen werden jetzt passend verkleinert statt mit »…« abgeschnitten; auf Notebook-Breite (900–1250 px) ist alles etwas kleiner, damit nichts verdeckt wird
- Website: **8 neue Stimmungsbilder** hinter »Nächstes Rennen« – je nach Wetter und Uhrzeit im Spiel: Nebel, Regen, Nacht, Dämmerung, früh morgens und Tag, für die Nordschleife eigene Bilder für Tag und Nebel
- Website: Bei **Tagrennen** passt das Bild jetzt zur **Landschaft der Strecke** (8 neue Bilder): trocken (Bathurst, Laguna Seca, Kyalami), Wald (Spa, Spielberg, Hockenheim), britisch grün, mediterran (Monza, Imola, Barcelona, Le Mans), Amerika, Südamerika, Stadtkurs (Adelaide, Long Beach, Azure) und Japan – gewählt über das Land, sonst über den Streckennamen
- Korrektur Website: Der Bereich News/Letztes Rennen/Tabelle wurde mit der Zeit immer höher (der News-Kasten maß seine gestreckte Höhe) – bleibt jetzt so groß wie der Inhalt
- Website/Suchmaschinen: Es steht jetzt überall, dass es eine **Automobilista-2-Liga** ist – im Seitentitel (»TGC Racing – Automobilista 2 Liga«), in der Beschreibung für Google und die Link-Vorschau, als strukturierte Daten (Sportverein, Sim-Racing) und sichtbar in der Fußzeile
- Hilfe: neuer Knopf **»Fehler melden / Idee ↗«** – öffnet das Support-Formular auf thegamecentral.de, AMS2 Server Control ist schon ausgewählt
- Website: Kopfbild ist wieder das **bekannte Streckenbild** – nur eine Woche nach einer beendeten Meisterschaft erscheint oben die Siegerehrung (die Stimmungsbilder gibt es im Band »Nächstes Rennen«)
- Discord: **Erinnerungen räumen sich auf** – zum Rennstart wird die letzte Erinnerung zu »🟢 Läuft gerade«, die älteren verschwinden, 2,5 Std. nach dem Start ist auch sie weg · eigener Webhook **»Termine«** · **Racer-Rolle**: wer will, wird bei »in 1 Stunde« angepingt (Rollen-ID im Tool) · **Meisterschaften als Forum**: jede Meisterschaft ein eigener Beitrag, darin Rennkalender, Ergebnisse und die komplette Tabelle · Korrektur: Servername »Name - | Meisterschaft« → »Name | Meisterschaft«
- Website: **Suchmaschinen** – echter Seitentitel schon im HTML, `robots.txt` und `sitemap.xml` (für die Google Search Console), kanonische Adresse; neuer Schalter **»In Suchmaschinen anzeigen«** (aus = Seite nur per Link, Google nimmt sie nicht auf)
- Website: Fußzeile »Erstellt mit **AMS2 Server Control** – kostenlos von **The Game Central**« mit Link zur Produktseite auf thegamecentral.de
- Hilfe: unten der **Lizenz-Hinweis** in einem Satz (kostenlos privat, nur unverändert weitergeben, kein Verkauf) – Klick öffnet die vollständige Lizenz
- Korrektur: **Herunterfahren von Windows** wurde vom Tool blockiert, wenn der Server noch lief (Rückfrage »Server läuft noch – stoppen?« bzw. »ungespeicherte Änderungen«). Wer dann wegging, hatte die ganze Nacht Server und Laptop an. Jetzt stoppt das Tool beim Herunterfahren den Server ohne Rückfrage und lässt Windows ausschalten
- Neu: **Ruhezeit im Dauerbetrieb** (optional, z. B. 0–8 Uhr, im Meisterschafts-Editor anhaken; standardmäßig aus) – nachts wird nicht weitergeschaltet, also kein Neustart und kein übersprungenes Rennen · Neu: **jeder Start/Stopp mit Grund** im Chat-Fenster und in `logs\server_ereignisse.log` (z. B. »Neustart – Grund: Dauerbetrieb (120 Min. niemand online)«), auch in der Diagnose-Datei
- Dauerbetrieb: Wurde im ganzen Durchgang **kein einziges Rennen gefahren** (alles übersprungen), beginnt der Kalender einfach wieder von vorn – **keine leere Saison** im Archiv und **kein endlos wachsender Kalender**
- Renn-Optionen: statt nur **»Standard«** steht jetzt der **echte Wert des Spiels** dabei, z. B. »Standard (An)«, »Standard (Automatisch)«. die Werte stammen aus dem Server selbst (nicht gesetzt = 0, Schadensstärke 100 %, Zeitraffer 1x). Startaufstellung »Standard« heißt jetzt »Nach Qualifikation«, Streckenzustand »Entwickelt sich«; Auswahlfelder breiter und ohne englischen Zusatz (»Aus« statt »Aus (Off)«)

### v0.26 (12.11.2026)
- Legenden-Abzeichen haben jetzt **eigene Bilder** (Goldhelm, Säulen-Tempel, Medaillen Bronze/Silber/Gold, Krone auf Kissen, Krone über Rennwagen)
- Korrektur: **Hochladen** zeigt jetzt in einer Zeile die aktuelle Datei, »Datei 12 von 82« und einen Fortschrittsbalken · Website: **Achievements** stehen in gleich großen Kacheln
- Neu: **Legenden-Abzeichen** – Legende (Platz 1), Hall of Fame (Top 10), Legenden-Bronze/-Silber/-Gold (250/1.000/2.500 Punkte), Thronhalter (lange am Stück Platz 1), Königsmörder (die Nr. 1 verdrängt). Damit es am Anfang nicht zu billig ist, gibt es sie (und die Legenden-News) erst ab einer Mindestzahl Rennen; alle Zahlen stehen unter **Einstellungen → Wertung & Punkte → Legenden-Wertung**
- Neu: **Ranglisten-News** für die Saison- und die neue **Legenden-Wertung** (bisher „Gesamt“): knapp an der Spitze, neue Nr. 1, Aufsteiger, Überholt / neu in den Top 10, Punkte-Meilensteine (100, 250, 500 …). Nur menschliche Fahrer; ein Klick öffnet die Rangliste und markiert die Fahrer
- Website-News: Klick auf eine **Punktestand-News** (knapper Abstand, neuer Führender, Matchball …) springt direkt zur **Tabelle** und markiert die Fahrer; **Rundenrekord** und **Siegesserie** öffnen das passende Rennen
- Website-News: **gewinnt die KI**, gibt es keine Sieg-Meldung für den KI-Fahrer mehr, sondern z. B. »Die KI war in Bathurst nicht zu schlagen – Bester Mensch: Fuma auf Platz 5«; die schnellste Runde in den News ist die eines Menschen
- Korrektur: **Meisterschaft ohne Neustart** – nach dem Rennen kam die Lobby manchmal noch mit der alten Strecke, weil das nächste Rennen zwei Sekunden zu spät geschickt wurde. Jetzt merkt das Tool das nächste Rennen schon beim Rennstart vor und prüft danach in der Lobby nach (bis zu 3-mal nachsetzen)
- Korrektur: der neue **Absturz-Schutz** meldete bei jedem gewollten Neustart (z. B. wegen Erfolgsballast) fälschlich »Server läuft nicht mehr« und hätte bei langsamem Start einen zweiten Server starten können – jetzt wartet er nach jedem Start 90 Sekunden
- Korrektur: Website im Internet zeigte den Server teils noch als **offline**, obwohl er lief – der Browser nahm die Daten aus seinem Zwischenspeicher. Jetzt werden die Daten immer frisch geladen, dazu legt das Tool eine `.htaccess` an (Seite, Daten und Kalender immer neu prüfen)
- **Server nach Absturz automatisch neu starten** (Einstellungen → Server → Sicherheit & Hinweise, Standard an): stürzt der Server ab oder wird er von außen beendet, startet ihn das Tool nach 10 Sekunden neu – höchstens 3-mal in 10 Minuten, danach Hinweis (Log, Infobereich). Nach »Server stoppen« passiert nichts
- **Tägliche Datensicherung** (Standard an): einmal am Tag ein ZIP mit Ergebnissen, Meisterschaften, Strafregister, Achievements, Vorlagen, Chat, Einstellungen, Addon-Rangliste und server.cfg in ServerControl\backups\daten – die letzten 14 bleiben. Knöpfe »Jetzt sichern« und »Sicherungen öffnen«
- **»Noch offen« auf der Übersicht**: kleine Leiste mit dem, was noch fehlt (Discord einrichten, Website ins Internet bringen, Impressum, Beispieldaten abschalten) – ein Klick springt an die richtige Stelle; ausblendbar
- Website: **Link-Vorschau** für Discord, WhatsApp, Facebook & Co. (Titel, nächstes Rennen, Vorschaubild mit Logo – das Bild, sobald »Website im Internet« eingetragen ist) und **Favicon** im Browser-Tab
- Hilfe: neuer Knopf **»Bilder & Anleitung ↗«** oben neben »Changelog« → Galerie auf thegamecentral.de
- **Termine & Zeitplaner** – neue Seite **»Termine«**: echte Termine mit Datum und Uhrzeit, **einmalig, wöchentlich oder alle 2 Wochen** (optional »bis«), einzelne Tage auslassen. Art: **Meisterschaftsrennen** (festes Rennen oder »nächstes offenes Rennen«), **Schnellrennen aus einer Vorlage** oder **offenes Fahren**
- **Rennkalender auf Knopfdruck**: erstes Rennen, Uhrzeit und Abstand (jede Woche, alle 2 Wochen, jeden Tag) wählen – das Tool trägt alle (offenen) Rennen einer Meisterschaft als Termine ein und kündigt den Kalender auf Discord an
- Rennkalender-Dialog: neue Auswahl **»nur ein Termin (nächstes Rennen)«** – trägt nur das nächste offene Rennen als einmaligen Termin ein, vorhandene Termine bleiben
- **Autostart zum Termin**: das Tool lädt das Rennen 30 Minuten vorher (einstellbar), die Lobby ist offen. Läuft gerade ein Rennen mit Spielern, wartet es bis zum Ende (höchstens 20 Minuten, einstellbar) und warnt 60 Sekunden vor dem Neustart im Chat. Rund um einen Termin pausiert der Dauerbetrieb; danach geht der Dauerbetrieb der vorherigen Meisterschaft weiter. Verpasste Termine (Tool aus) werden nicht nachgeholt, nur im Log vermerkt
- **Erinnerungen** am Vortag, 1 Stunde und 10 Minuten vorher – im Spiel-Chat und auf Discord (mit Uhrzeit in der Zeitzone jedes Lesers)
- Website: neue Seite **»Kalender«** mit Monatsübersicht und Terminliste (Uhrzeiten in der Zeitzone des Besuchers, Streckenumriss, Knopf **»In meinen Kalender«**); der Countdown »Nächstes Rennen« zählt jetzt zum echten Termin
- **Kalender-Abo (iCal)**: `kalender.ics` wird mit der Website erzeugt und hochgeladen – ohne Namen und Steam-IDs, nur die Termine
- Navigation etwas enger, damit »Termine« auch im kleinsten Fenster Platz hat
- **Erste Schritte**: auf der Startseite gleich **»Einstellungen importieren …«** und **»Meisterschaft importieren …«** – z. B. zum Übernehmen vom alten PC
- **Erste Schritte → Autos**: **»GT3 (alle Generationen)«** statt nur GT3 Gen2 – GT3 und GT3 Gen2 fahren zusammen (wie bei den Rennserien-Paketen)
- **Hilfe-Fenster**: oben jetzt das Logo »AMS2 Server Control« statt Rad mit Schriftzug »SERVER / CONTROL«
- Korrektur: **Servername mit Strecke bzw. Meisterschaft** (Option »… an den Servernamen anhängen«) steht jetzt auch **oben im Tool, in der Titelleiste und in Discord** – vorher nur in der Serverliste im Spiel
- Website → Hochladen: Hinweis **»Kein Webspace? … mit XAMPP vom eigenen PC«** öffnet eine Anleitung (auf eigene Verantwortung): XAMPP nur mit Apache, fertige Zeilen für die httpd.conf mit dem eigenen Website-Ordner zum Kopieren, Portfreigabe, DynDNS (MyFRITZ!, DuckDNS), DS-Lite, Sicherheit
- Website-Übersicht: **»Nächstes Rennen« als breites Band oben** – großer Streckenumriss, Name, Termin, Knopf **»In meinen Kalender«** und großer Countdown; darunter News · Rennen davor · Tabelle mit Werbung (auf dem Handy untereinander)
- Website: **Countdown ohne große orange Fläche** – im TGC-Design dunkle Kacheln mit orangen Ziffern, in den anderen Designs wie eine Rennuhr (weiße Ziffern mit Doppelpunkten)
- Korrektur: News »Erleichterung …« zeigte unter Windows 10 ein leeres Kästchen statt des Symbols (jetzt 🎈)
- Website-Übersicht: **breiterer Rahmen** und **mehr Abstand** zwischen News, Nächstes Rennen und Tabelle; **alle drei Spalten gleich hoch** – Tabelle und Werbung schließen unten mit der Mitte ab
- Korrektur: der **News-Kasten** wechselt nicht mehr die Größe (jede Meldung gleich hoch, Titel höchstens 2 Zeilen, Text 1 Zeile)
- Statistik: **Klick auf ein Auto** zeigt, wer es fährt (Runden, km, Rennen, Siege, Podien), **Klick auf eine Strecke** zeigt Rundenrekorde und alle Fahrer nach Bestzeit, **Klick auf einen aktiven Fahrer** öffnet die Fahrerkarte
- Meisterschaften: **Trennlinie** zwischen den Kärtchen und der gewählten Meisterschaft, deren Kopf mit Wappen jetzt mit Rahmen
- Korrektur: Kalender-Seite und Meisterschafts-Seite nutzten dieselbe Kennung für den Hinweistext

### v0.25 (12.11.2026)
- **Website hochladen per FTPS** – neuer Reiter Website → **Hochladen**: Server, Benutzer, Passwort, Ordner; das Passwort wird mit der Windows-Verschlüsselung gespeichert (nur dein Windows-Benutzer kann es lesen) und nur verschlüsselt übertragen. Knöpfe **»Verbindung testen«** (anmelden, Testdatei schreiben und löschen), **»Jetzt hochladen«**, **»Alles neu hochladen«** und eine **Anleitung für ALL-INKL**
- Upload läuft **im Hintergrund** (das Tool hängt nicht) und schickt **nur geänderte Dateien** – meist nur die Daten der Seite; Bilder zuerst, Seite zuletzt. **Automatisch** nach jedem Rennen und bei Start/Stopp, höchstens alle 2 Minuten (abschaltbar). Klare Fehlermeldungen auf Deutsch (z. B. »Passwort falsch«, »Server nicht gefunden«, »Zertifikat passt nicht«)
- **Impressum & Datenschutz**: zwei Link-Felder, die Links stehen in der Fußzeile jeder Seite; ohne Impressum fragt das Tool vor dem Hochladen nach
- **Anleitung »Website ins Internet«** als eigenes Fenster mit Bildlauf (Knopf »Anleitung Webspace«): Ordner anlegen, Subdomain oder eigene Domain, SSL, eigener FTP-Benutzer nur für diesen Ordner, Eintragen im Tool, Testen, Impressum/Datenschutz, Sicherheit und Hilfe bei Fehlern – allgemein, mit Beispielen für ALL-INKL
- Korrektur: Community → »Persönliche Begrüßung«: der Platzhalter-Hinweis war abgeschnitten (jetzt drei volle Zeilen)
- Chat: **!nodata** – der eigene Name verschwindet von der Website (dann »Fahrer 1«, »Fahrer 2« …), **!data** zeigt ihn wieder; beide immer aktiv. Neuer Befehl **!web** schickt den Link zur Website. Die Server-Regeln der Website erklären !nodata
- Chat: **!steam** – der Fahrer gibt selbst einen **Link zu seinem Steam-Profil** auf seiner Fahrerkarte frei, **»!steam aus«** nimmt ihn wieder weg; ohne Zustimmung gibt es keinen Steam-Link, bei !nodata bleibt er immer aus. Die Server-Regeln der Website erklären !steam
- Website: **Schriften lokal** (Titillium Web, Oswald, Barlow Condensed, SIL Open Font License) – die Seite lädt nichts mehr von Google und baut keine Verbindung zu fremden Servern mehr auf (Datenschutz)
- Website: das **Lauflicht der Kopf-Linie** läuft jetzt einmal durch und macht danach 10–15 Sekunden Pause (vorher ohne Pause)

### v0.236 (09.11.2026)
- Website: **neues Logo »AMS2 Server Control«** in der Fußzeile (Link zu GitHub) und in der eigenen Werbung
- **9 neue Achievements** mit eigenen Abzeichen: Saubere Linie (10 Rennen in Folge ohne Verwarnung), Hattrick (3 Siege in Folge), Regenmeister (Sieg im Regen), Nachtfalke (10 Rennen mit Start zwischen 20 und 5 Uhr), Grüne Hölle (5 Rennen auf der Nordschleife beendet), Langstrecke und Langstrecken-Profi (1 bzw. 10 Rennen ab 60 Minuten beendet), Formel-Fahrer (10 Rennen mit Formel-Autos), Meister (eine Meisterschaft gewonnen). Zählen ab dieser Version; für Regen und Nacht merkt sich das Tool Wetter und Startzeit, während es das Rennen live sieht
- Website: **Ehrenpreise mit eigenen Abzeichen** statt Emojis (Treuester Fahrer, Pechvogel, Ballast-König, Pole-König, Abrissbirne)
- Website: **Meisterschafts-Wappen** – neues Carbon-Wappen statt des gezeichneten Logos (Startseite, Kopfzeile, Meisterschafts-Kärtchen und neu oben in der Meisterschafts-Ansicht). Im Wappen stehen Saison, Name der Meisterschaft und Klassen; lange Namen werden automatisch kleiner gesetzt. Kleine Wappen (Kopfzeile, Kärtchen) zeigen ein Kürzel aus den Anfangsbuchstaben (z. B. »TGC«, »CN«), der Name steht daneben. Der orange Rand leuchtet dezent, ein Lichtpunkt läuft rundherum (aus bei »Bewegung reduzieren«)
- Website: **Gag-Werbung im Fenster** – Klick auf eine Werbung öffnet sie jetzt wie die Fahrerkarte als Fenster über der Seite; schließen mit ×, Klick daneben oder Esc
- Website: **neue Werbebilder** – neu gemalte Bilder für Apex Kaffee, Kiesbett Reisen, BUSTED, Flutsch-Öl, Green Flag Apotheke, Boxengasse TV und AMS2 Server Control; Boxenstopp Carwash hat jetzt auch Bilder
- Website: **Werbebilder aussortiert** – Ballast-Diät (2 Bilder), Boxenfunk Energy (1) und Flutsch-Öl (Banner) entfernt; jetzt: Ballast-Diät 1, Boxenfunk 2, Flutsch-Öl 1 Bild
- Website: **10 weitere echte Streckenumrisse** aus OpenStreetMap: Hockenheim, Monza, Silverstone, Kansai GP (Suzuka), Brands Hatch, Donington, Interlagos, Road America, Bathurst und **Le Mans** (aus Rennstrecke und Landstraßen zusammengesetzt, 13,6 km). Strecken ohne echten Umriss zeigen eine **gestrichelte Linie mit »Symbolbild«**, damit klar ist, dass das nicht der echte Verlauf ist
- Website: **Rennfenster** – Klick auf eine Rennkarte im Meisterschafts-Kalender oder auf ein Rennen unter »Ergebnisse« öffnet ein Fenster wie die Fahrerkarte: Strecke, Datum, Wetter, Dauer, Podium, Pole, schnellste Runde, Klassensieger und die ganze Ergebnisliste (Auto/Klasse, Runden, Zeit/Abstand, beste Runde, Punkte, Strafen, DNF, KI). Klick auf einen Fahrer öffnet seine Fahrerkarte. Ergebnislisten gibt es für Rennen, die das Tool ab dieser Version auf die Website bringt
- Website: **5 neue Fahrzeug-Silhouetten** – GT4, Kart, Copa Truck, Formel klassisch (Classic, Retro, Vintage, V10) und Stock Car/V8 (Stock Car Brasil, Stock USA, Supercars, Opala) bekommen eigene Bilder statt GT3-, F1- oder DTM-Bild
- Website: **»Letztes Rennen« wechselt** auf der Startseite alle 9 Sekunden zwischen den **letzten 5 Rennen – egal welche Meisterschaft oder Schnellrennen** – und die **Tabelle daneben wechselt mit** (Tabelle der passenden Meisterschaft, bei Schnellrennen die Rangliste; »Ganze Tabelle« öffnet genau diese Meisterschaft) (Punkte zum Umschalten, hält an, solange die Maus darüber ist). Klick auf die Karte öffnet das Rennfenster, Klick auf einen Fahrer seine Fahrerkarte; Konfetti gibt es weiter nur fürs neueste Rennen
- Website: **Carbon-Hintergrund** im TGC-Design – Carbon-Gewebe mit orangen Fäden (12 % Deckkraft) und leichtem orangem Glühen (reines CSS, keine Bilddatei). Der Inhalt liegt in einem **festen dunklen Rahmen**, das Carbon ist nur außen links und rechts zu sehen; das Headerbild läuft darunter auf 20 px aus. Mitten im Übergang liegt eine **orange Leuchtlinie** mit zwei Lauflichtern wie bei den Wappen – eins startet links, eins rechts, sie kreuzen sich in der Mitte (aus bei »Bewegung reduzieren«). **Wählbar** im Tool unter Website → Ansehen → »Hintergrund«: **Schwarz / Carbon / Carbon orange / Asphalt / Asphalt orange** (wirkt sofort). Asphalt = nahtlose Kachel aus ComfyUI (dunkler Renn-Asphalt, bei »orange« mit Funken). **Standard: Asphalt orange**. Auch der **Footer** sitzt in einem eigenen Rahmen; die **Rahmenfarbe** ist wählbar (Website → Ansehen → »Rahmen«: **Grau** oder **Orange** mit leichtem Leuchten, Standard Grau). Neu: **Schieberegler »Sichtbarkeit«** für den Hintergrund (0–100 %) und **»Funken aufleuchten lassen«** (nur Asphalt orange, Standard an): die orangen Funken leuchten in 4 Gruppen zufällig wirkend auf, ihre Stärke folgt der Sichtbarkeit (60 % schwächer als der Hintergrund, nur 1 der 4 Gruppen), und bei weniger Sichtbarkeit leuchten auch weniger Funken (ruhig bei »Bewegung reduzieren«). Der **Kopfbereich ist auf allen Seiten gleich** (Wappen, Titel, Server-Status, »Jetzt beitreten«, »Presented by«, Übergang und Leuchtlinie). Dunkel und Hell bleiben unverändert
- Website: **Eigener Reiter »Rangliste«** – die Server-Rangliste (alle gewerteten Rennen, Meisterschaften und Schnellrennen) hat jetzt eine eigene Seite mit Umschalter **Saison / Gesamt** (Gesamt = alle Rennen seit Serverstart) und zeigt bis zu **100 Fahrer** (vorher 20, unten auf »Ergebnisse«)
- Website: **»Unsere Meister«** auf der Übersicht – die Sieger der letzten 3 beendeten Meisterschaften mit 2. und 3. Platz; Klick auf den Namen öffnet die Fahrerkarte, Klick auf die Karte die Meisterschaft
- Website: **Neue Achievements wackeln auf der Fahrerkarte, bis man sie einmal anklickt** (der Browser merkt sich das; ruhig bei »Bewegung reduzieren«)
- Website: **Statistik per Klick** – Klick auf ein Klassen-Abzeichen der Fahrerkarte öffnet ein Fenster mit Prozent-Balken: Strecken (Anteil, km, Rennen, P1/P2/P3, Bestzeit) und Autos der Klasse (Anteil, km, Rennen, Siege, Podien); Umschalter **»Ich / Server«**. Auch auf der Statistik-Seite sind die Klassen anklickbar (Server-Sicht). Das Tool zählt dafür jetzt auch die Kilometer pro Strecke und Auto
- Website: **Themen-Abzeichen** auf der Fahrerkarte nach Klassengruppen (ab 100 Runden, mind. 60 % in einer Gruppe): Formel-Puritaner, Classic-Fan, GT-Spezialist, Langstreckler, Straßenkönig, dazu **Allrounder** (4+ Gruppen) – alle mit eigenen Abzeichen aus ComfyUI
- Website: **Rennserien-Achievements** »Halbzeit« (mind. die Hälfte der Rennen einer Meisterschaft, Silber) und »Komplett« (alle Rennen einer beendeten Meisterschaft, Gold) – jede Meisterschaft ab 3 Rennen zählt als Rennserie, mehrfach erreichbar (»×2«), Klick zeigt die Liste der Meisterschaften; mit News und eigenen Abzeichen aus ComfyUI
- Website: **TGC-Logo** (Chip, aus ComfyUI) in der Fußzeile neben dem AMS2-Server-Control-Logo, eigene **TGC-Anzeige** in der Werbe-Rotation und im Kopf ab und zu »Presented by **The Game Central**« (sonst wie bisher ein Spaß-Sponsor)
- Website: **Mini-Streckenumrisse** in der Strecken-Tabelle und bei »Lieblingsstrecke« der Fahrerkarte, in »Beliebteste Strecken« der Statistik und im Statistik-Fenster; **3 weitere Varianten** aus OpenStreetMap: Brands Hatch Indy, Donington National, Hockenheim Short B
- **»Jetzt beitreten«** (AMS2 ab v1.6.5): Knopf direkt neben der Server-Status-Anzeige (nur wenn der Server online ist) und im Kasten »So trittst du bei« – startet AMS2 über Steam und verbindet direkt (`-connect IP:Port`). Die Adresse (öffentliche IP automatisch oder eigener DynDNS-Name) steht **nicht als Text** auf der Website und wird auch beim Drüberfahren nicht angezeigt, nie ein Passwort. Neu im Tool unter Website → Ansehen → »Jetzt beitreten«. **Discord:** Steam-Links sind dort nicht anklickbar – deshalb verlinken die Discord-Nachrichten (»Mitfahren«) auf die neue Seite `beitreten.html` der Website, sobald unter »Website im Internet« eine Adresse eingetragen ist
- Website: **Gag-Sponsor in den News** – etwa jede 4. News trägt »Präsentiert von / Powered by / Bereitgestellt von Boxengasse TV« (nur wenn die Gag-Werbung an ist; Klick öffnet die Werbung)
- Website: **Neue News im Stil von Rennkommentaren** (je Art mehrere Sprüche): ⚔️ knappes Duell in der Tabelle (≤ 5 Punkte), 👑 neuer Tabellenführer, 🚀 Aufholjagd (+3 Plätze), 💥 Tabellenführer fällt aus, 🏋️ mehr Erfolgsballast / 🪶 Ballast los fürs nächste Rennen, 📸 Fotofinish (< 0,5 s), 🎯 Grand Slam (Pole + Sieg + schnellste Runde), 🍾 erster Sieg, 🛑 Siegesserie gerissen. **Achievement-News zeigen das echte Abzeichen** als Symbol
- Website: **News anklickbar** – Meisterschafts-News (neue Meisterschaft, Matchball, Finale, Meister, Highlight) öffnen die Meisterschaft, Siege das Rennfenster, Achievements, Rekorde, Serien und neue Fahrer die Fahrerkarte
- Website: **Abzeichen groß ansehen** – Klick auf ein Achievement auf der Fahrerkarte zeigt es groß mit Name, Beschreibung und Datum (nicht erreichte grau mit Hinweis, was fehlt)
- Website: **Marker auf der Fahrerkarte im Rennsport-Look** – schräg in Rennschrift, Status-Punkt (grün pulsierend, rot blinkend), Fair-Play mit eigenem Abzeichen und Gold-Schimmer, kleine Symbole bei »Dabei seit« und »Zuletzt«
- **Virtuelle Reparaturkosten**: Das Tool zählt jetzt jeden Aufprall im Rennen mit (auch ohne Idioten-Regel) und rechnet ihn in Euro um (Aufprallstärke × 10 € × Klassen-Faktor: Hypercar/LMP ×3, Formel ×2, GT ×1,5, Tourenwagen/Classic ×1, Cup ×0,5, Kart ×0,1). Auf der Fahrerkarte: verursacht, abbekommen, teuerster Crash – dazu ein persönliches Angebot der **BUSTED Versicherung**; in der Rangliste eine Spalte »Schaden €« (Klick sortiert); neuer Ehrenpreis **Abrissbirne**. Zählt ab dieser Version, ältere Rennen haben keine Werte
- **Ein Link für alles**: Ist »Link für {link}« leer, nimmt das Tool den Discord-Link aus den Website-Einstellungen
- Neuer Chat-Befehl **`!discord`** – schickt dem Fragenden den Discord-Link privat (abschaltbar unter Community → Willkommen & Chat)
- Neue Unterzeile: *»Die ultimative All-in-One-Lösung für deinen Automobilista 2 Dedicated Server«* in der Hilfe und in der Fußzeile der Website
- Korrektur: Community → Willkommen & Chat – die Knöpfe »Speichern« überdeckten den Hinweis unten, der Platzhalter-Hinweis war abgeschnitten
- Hinweis ergänzt (Hilfe/README und Website-Fußzeile): Namen von Rennserien, Fahrzeugen und Strecken (z. B. IMSA, DTM) sind Marken ihrer jeweiligen Eigentümer

### v0.235 (08.11.2026)
- Website: **eigene Achievement-Abzeichen** statt Emojis – 12 runde Abzeichen (Bronze/Silber/Gold/Platin) auf der Fahrerkarte und im »Neues Achievement«-Hinweis; noch nicht erreichte bleiben grau
- Website: **Werbung mit Bildern** – jede Gag-Werbung hat jetzt 3 Motive, die beim Wechseln durchrotieren (kleines Bild in der Werbebox, großes Bild auf der Spaß-Seite, dort per Punkte umschaltbar)
- **4 neue Gag-Werbungen**: Flutsch-Öl, Green Flag Apotheke, Boxengasse TV und Boxenstopp Carwash (Deutsch und Englisch)
- Die Bilder liegen als eigene Dateien im Ordner `website\Server1\img` (werden automatisch geschrieben)

### v0.234 (08.11.2026)
- Website: **16 echte Strecken-Silhouetten** aus OpenStreetMap-Daten – Nordschleife 24h, Nürburgring GP, Spa, Imola, Hungaroring, Jerez, Barcelona, Spielberg, Kyalami, Montreal, Sebring, Road Atlanta, Laguna Seca, Watkins Glen, Daytona (Sportwagen-Kurs) und Indianapolis (Road Course); alle anderen Strecken zeigen weiter den Platzhalter

### v0.232 (08.11.2026)
- Korrektur: Nach dem Minimieren in den Infobereich wurde das Tool beendet – jetzt läuft es im Infobereich weiter
- **Symbol im Infobereich** (unten rechts neben der Uhr) mit Status-Punkt: grün = Server läuft, grau = gestoppt, orange = startet/Update; Mauszeiger zeigt Strecke und Spieler, Doppelklick öffnet das Fenster
- **Rechtsklick-Menü**: Öffnen, Server starten/stoppen, Neustart, nächstes Meisterschaftsrennen, Chat, Website öffnen, Beenden
- **Minimieren legt das Tool in den Infobereich**; **Hinweise** bei Serverstart/-stopp, Rennende (Sieger) und neuem Update – nur, wenn das Fenster nicht zu sehen ist; optional **»Im Infobereich starten«** (alles unter Einstellungen → Server → Anzeige)
- Website: erste echte **Strecken-Silhouette** – Nordschleife 24h aus OpenStreetMap-Daten (Kalender und »Nächstes Rennen«), die anderen Strecken behalten den Platzhalter

### v0.231 (08.11.2026)
- Website: langer Servername im Seitenkopf wird nicht mehr abgeschnitten – der Kopf nutzt mehr Breite, die Schrift wird bei Bedarf etwas kleiner, erst dann kommt »…« (ganzer Name beim Darüberfahren)
- Hilfe-Fenster: Versionsnummer unten links war von den Knöpfen verdeckt

### v0.23 (08.11.2026) – Discord, Chat & Komfort
- **Meisterschaft im Discord ankündigen** per Schalter in Schritt 1: Nach dem Speichern wird sie gepostet, spätere Änderungen **aktualisieren** die Nachricht, beim **Löschen** der Meisterschaft verschwindet sie auch im Discord
- **Highlight-Strecken** (Nordschleife, Spa, Bathurst, Le Mans, Monza, Interlagos, Daytona, Imola): Startet dort ein Rennen, gibt es eine Sonder-Ankündigung im Discord mit lustigem Text (»Wohnmobile mit Augsburger Kennzeichen …«); auch in der Meisterschafts-Ankündigung und als News auf der Website
- **Achievements privat**: Wer nach dem Rennen ein Achievement freischaltet, bekommt eine private Chat-Nachricht
- Neue Chat-Befehle **`!mystats`** (eigene Statistik und Status) und **`!achievements`** (eigene Achievements und das nächste Ziel) – Antwort nur an den Fragenden
- **Wetter würfeln mit Wetterwechseln**: Der Würfel bestimmt jetzt auch, wie oft das Wetter im Rennen wechselt (Gewichtung keiner/1×/2×/3× unter Meisterschaften → Automatik); neuer **Würfel pro Rennen** neben »Wetter Rennen« in der Meisterschaft
- **Desktop-Verknüpfung**: Beim ersten Start einer neuen Version (auch nach der Installation) fragt das Tool einmal nach einer Verknüpfung (Ja / Nein / Nicht mehr fragen); dazu ein Knopf in der Hilfe
- **Backup beim Update**: Die bisherige EXE wird vor jedem Update gesichert (`ServerControl\backups\exe`); in der Hilfe **»Zurück zu v…«** setzt auf die letzte Version zurück (und sichert dabei die aktuelle)
- **Website ganz abschaltbar** unter Einstellungen → Server → Anzeige: Der Menüpunkt verschwindet, es werden keine Website-Dateien geschrieben

### v0.221 (08.11.2026)
- **Website hat einen eigenen Menüpunkt** links (unter Community) mit den Reitern **Allgemein**, **Bereiche & Regeln** und **Ansehen** – vorher Community → Website
- Website: fette Schrift in Ergebnissen, Rangliste und Fahrerkarte war verschmiert (wurde zu extra-fett) – jetzt überall sauber

### v0.22 (08.11.2026) – Website übersichtlicher
- **Neuer Aufbau mit Reitern**: Übersicht, Meisterschaft, Ergebnisse, Fahrer, Statistik, Server-Regeln – kein langes Scrollen mehr; am Handy sitzen die Reiter unten
- **Übersicht** in 3 Spalten: **News wechseln automatisch** (immer 3 sichtbar), nächstes Rennen mit Countdown, letztes Ergebnis mit **Konfetti beim Podium** (einmal pro Rennen), Tabelle Top 5, Gag-Werbung und **Fun-Facts** (»12.430 km = 0,3× um die Erde«)
- **Alle Meisterschaften** als Kärtchen (läuft, geplant, beendet) – Klick zeigt Kalender, Wertung und den neuen **Punkte-Verlauf** (Linien pro Fahrer, Namen zum Ein-/Ausblenden); **Champions-Galerie** mit allen Meistern
- **Ehrenpreise**: Treuester Fahrer, Pechvogel (meiste Ausfälle), Ballast-König, Pole-König
- **Server-Regeln**: Servername mit Kopier-Knopf und Anleitung zum Beitreten, Regeln aus den Einstellungen automatisch (Idioten-Regel, Wertung, Klassen-Kick, Chat-Befehle, Passwort) plus eigene Regeln aus dem Tool
- **Fahrerkarte im TV-Look** (breit, mit Aufklapp-Animation); bei BUSTED IDIOT bleibt das Bild grau und nur der Stempel **glüht rot**
- **Gag-Werbung wechselt** an mehreren Stellen; Klick öffnet eine kleine Spaß-Seite des Fantasie-Sponsors
- Im Tool: **Bereiche ein- und ausschalten** und **eigene Regeln** unter Community → Website; Website liegt jetzt in `ServerControl\website\Server1`
- Korrekturen: Schrift bei News und Streckennamen war verschwommen (weniger fett, keine künstliche Fettschrift mehr); Beispieldaten nur noch mit echten AMS2-Autos

### v0.21 (07.11.2026) – Lokale Website
- **Website** im Ordner `ServerControl\website` (neuer Reiter Community → Website): Meisterschaft mit Kalender, Wertung und Podium, **News** (Siege, Siegesserien, Rundenrekorde, Achievements, Matchball, neue Fahrer), letzte Ergebnisse, Saison-Rangliste, Fahrerfeld mit **Fahrerkarte**, **Server-Statistik** (meistgefahrene Autos, beliebteste Strecken, Klassen, aktivste Fahrer, Rundenrekorde), Server-Status
- **Achievements animiert** (Plopp, Wackeln, Leuchten, »NEU!«, Einblendung mit Konfetti einmal pro Besucher), **3 Designs** + Auto, **Gag-Werbung** (abschaltbar), **Beispieldaten** zum Ausprobieren
- Aktualisiert sich nach jedem Rennen, beim Serverstart/-stopp und per Knopf; Knöpfe »Website öffnen«, »Jetzt aktualisieren«, »Ordner öffnen«
- Korrekturen: Firewall-Knopf nutzt das Windows-Werkzeug netsh (Norton hatte die versteckte PowerShell als Schadsoftware erkannt); fehlende englische Texte ergänzt; Punkte-Tabelle in der Discord-Meisterschaftsankündigung

### v0.2 (06.11.2026) – Discord + Netzwerk
- **Discord-Benachrichtigungen** (neuer Reiter Community → Discord): Webhooks für Server-Status, Ergebnisse und Meisterschaften, verschlüsselt gespeichert, mit **Test senden**; **Server online/offline** als eine Nachricht, die laufend aktualisiert wird; **Ergebnis** nach jedem Rennen (Podium, Klassensieger, schnellste Runde, Tabellenspitze, optional BUSTED IDIOTs); **neue Meisterschaft** automatisch beim ersten Rennen oder per Knopf »Discord«; Servername zum Kopieren für die Suche im AMS2-Serverbrowser; Deutsch oder English
- **Netzwerk-Check** unter Einstellungen → Netzwerk mit **Ampel auf der Übersicht**: Windows-Firewall (Knopf »Firewall freigeben«), öffentliche IPv4 / DS-Lite, Port 9000 nach außen offen, **Steam-Serverbrowser-Check** automatisch nach dem Serverstart (ohne API-Schlüssel), **Ports per UPnP freigeben**
- **Router-Anleitung**: FRITZ!Box mit Bildern Schritt für Schritt, dazu Speedport, Vodafone Station, o2 HomeBox, TP-Link, ASUS, Netgear und andere Router mit Kurzanleitung und Hersteller-Link; IP und Ports schon eingesetzt; auch im Einrichtungs-Assistenten

### v0.199 (02.11.2026)
- **Meisterschaft ohne Neustart**: Nach dem Rennen lädt das Tool das nächste Rennen automatisch – sind Spieler online, live an den Server (alle bleiben in der Lobby), sonst per Neustart. Im Chat: nächste Strecke, Tabellenspitze und der eigene Ballast. Ändert sich der Erfolgsballast, startet der Server nach einer Ansage 30 s später neu (der Server liest den Ballast nur beim Start – getestet)
- **Menü aufgeräumt**: neue Seite **»Community«** (unter »Strafen«) mit »Willkommen & Chat«, später Discord und Website; **VIP-Liste, reservierte Plätze und Admin-Befehle** auf der Seite **Fahrer** (Reiter »VIP & Admins«); **Meisterschaft ohne Neustart, Ansagen und Zufallswetter** unter **Meisterschaften → Automatik**; in den Einstellungen bleibt »BoP & Klassen-Limit«. Jeder umgezogene Reiter hat eigene Speicher-Knöpfe
- **Idioten-Regel** (statt Rüpel-Schutz, standardmäßig aus): zählt Crashs im Rennen als Punkte nach der **Aufprall-Stärke**, die der Server meldet – harter Einschlag 1, Kontakt ½, leichter Rempler 0; mit KI ½, derselbe Gegner nochmal ½, Startphase (20 s) ½ außer bei harten Einschlägen, **Abdrängen** (das andere Auto knallt kurz danach in die Bande) +½, Massenkarambolage (4+ Autos in 5 s) höchstens 1 – außer für den Auslöser, der 3 oder mehr Autos trifft. Punkte verfallen nach einstellbarer Zeit (Standard 5 Min.). Verwarnung ab 2, letzte Verwarnung ab 4, Kick ab 6 Punkten mit der Meldung **»BUSTED IDIOT«** (in beiden Sprachen); Wiederholungstäter bekommen eine Sperre; VIPs und Admins ausgenommen
- **Fahrer-Status**: normal → auffällig (1× gekickt, Verwarnungen kommen früher) → BUSTED IDIOT (mehrmals gekickt); beim Beitritt bekommen markierte Fahrer einen Hinweis, optional öffentliche Warnung; **zweite Chance** nach einstellbar vielen sauberen Rennen (Standard 5)
- **Testmodus** für die Idioten-Regel: KI zählt voll, Admins zählen mit, kein echter Kick/Bann (»TEST: Du würdest jetzt gekickt«), jeder Crash mit Punkten im Chat-Fenster – plus Rohdaten der Crash- und Abkürzungs-Ereignisse zum Prüfen
- **Strafregister und Achievements pro Steam-ID**: Verwarnungen, Kicks, Banns, letzter Vorfall, Statistik (Rennen, Siege, Podien, Poles, schnellste Runden, Runden); Achievements (Meilensteine, Erster Sieg, Seriensieger, Podiumsjäger, Polesetter, Zeitenjäger, Eisenmann, Fair-Play) bleiben für immer – vorhandene Ergebnisse werden beim ersten Start nachgetragen. Rechtsklick in der Fahrerliste: Strafregister anzeigen, Status hoch-/zurückstufen, Strafregister zurücksetzen
- **Rennsperre** für Wiederholungstäter (neuer Standard statt Stunden): erste Sperre 3 Rennen, danach gleich viel dazu (3 → 6 → 9) oder verdoppeln (3 → 6 → 12), höchstens 12 Rennen (alles einstellbar), optional »dauerhaft ab der X. Sperre«. Das Tool zählt nach jedem Rennen runter und kickt gesperrte Fahrer beim Beitritt (»⛔ noch 2 Rennen gesperrt«); das Rennen mit dem Kick zählt nicht mit
- Neue Seite **»Strafen«** im linken Menü: **Übersicht** (alle auffälligen Fahrer mit Status, Verwarnungen, Kicks, wievielte Sperre, Restsperre, letzter Vorfall; Rechtsklick: Strafregister, Sperre aufheben/verlängern, Status hoch/runter, zurücksetzen), **Sperrliste** (Renn-/Zeitsperren und dauerhafte Banns – vorher auf der Fahrer-Seite), **Strafen der Rennleitung** (aufheben) und **Einstellungen** (die Idioten-Regel ist hierher umgezogen)
- **Begrüßung im Spiel-Chat wird nicht mehr abgeschnitten**: lange private Nachrichten (Begrüßung, Meisterschaftsstand, Ballast, `!rank`) werden auf mehrere kurze Zeilen verteilt, eine alle 2,5 Sekunden; eigene Texte können mit `|` selbst getrennt werden, neuer Platzhalter `{races}`
- **Ergebnistabelle schmaler**: kurze Überschriften (Rd., Zeit, Abst., Beste, Pkt., %) mit vollem Namen als Tooltip; die CSV-Datei behält die vollen Namen
- Spalte **»Verwarnungen«** in der Fahrerliste und in der Meisterschaftstabelle (z. B. »⚠ 2 · 1× Kick« oder »⛔ noch 2 Rennen«), gelb bei auffälligen, rot bei gesperrten Fahrern bzw. BUSTED IDIOTs – in der Tabelle nur, wenn jemand Einträge hat
- Hauptfenster startet breiter (1600 × 900); **Monitor** steht im Menü jetzt unten bei Hilfe und Einstellungen
- Standard-Servername jetzt **»AMS2 Server Control Server«**; jede Installation bekommt eine eindeutige **Server-ID**
- **Admin-Befehle im Spiel-Chat**: `!skip`, `!skiprace`, `!restart`, `!kick Name`, `!ai an/aus`, `!admin` – nur für eingetragene Steam-IDs
- **Dauerbetrieb (Community-Modus)** pro Meisterschaft: niemand online → Rennen ohne Wertung überspringen; am Kalender-Ende von vorn (Punkte laufen weiter oder neue Saison mit Archiv); optional Wetter bei jedem Rennen neu würfeln
- **Meisterschaft Schritt 2**: Rennserie als Streckenquelle – »keine Rennserie« zeigt alle Strecken, eine Serie nur deren Rennen; einzeln holen oder alle übernehmen (ersetzen oder anhängen), Serien mischbar, ✓ für schon eingetragene Rennen
- **🎲 Zufall**: Zufalls-Saison, Wetter würfeln (Gewichtung einstellbar), zufällige Strecke und zufälliges Datum (Schnellrennen und Meisterschaft)
- Nach dem Rennen wird die nächste Strecke im Chat angesagt (auch bei Rotation)
- Server-Schalter »Anti-Rüpel-Kollisionen« heißt jetzt **»Ghosting bei Falschfahrern & Stehenden«** (mit Erklärung im Tooltip)
- **Server starten** startet das nächste Rennen der Meisterschaft, die gerade auf der Meisterschafts-Seite geöffnet ist (statt des Schnellrennens)
- **Rechtsklick** in Fahrerliste und VIP-Liste: **Steam-ID kopieren** und **Als Admin eintragen / austragen**
- **Speichern unter Einstellungen** behält eine laufende Meisterschaft (vorher wurde dabei auf das Schnellrennen umgeschaltet); nur »Rennen starten« / »Nur speichern« im Schnellrennen wechseln zum Schnellrennen
- `!skiprace` überspringt das Rennen **ohne Neustart**: das nächste Meisterschaftsrennen wird live geladen und alle bleiben auf dem Server – in der Lobby wechselt die Strecke sofort; während einer Session wird sie fürs nächste Event geladen und der Chat erklärt den Weg: Rennen starten lassen → zurück in die Box → zurück in die Lobby; übersprungene Rennen zählen nicht. Gibt es kein weiteres Rennen, kommt ein Hinweis
- `!skiprace` während einer Session: Ist das nächste Rennen schon geladen, kommt der Hinweis »Schon geladen: … kommt, sobald ihr wieder in der Lobby seid«; »übersprungen« wird zurückgesetzt, wenn das Rennen wieder geladen oder als nicht gefahren markiert wird
- `!skiprace` startet den Server nie neu – auch nicht, wenn sich der Erfolgsballast ändert (Hinweis im Chat)
- 🎲-Knöpfe orange mit schwarzem Würfel, damit er gut zu sehen ist
- **Zeitraffer-Rennen**: Schnellrennen → Ablauf mit Knöpfen 20/30/45/60/90/120 min (oder frei, z. B. 40) und »Gefühlte Dauer« 6/12/24 h – das Tool wählt die passende Zeitraffer-Stufe (1x–60x) für Tageszeit und Wetter und zeigt, was im Spiel vergeht (inkl. Hinweis »durch die Nacht«). In der Meisterschaft pro Rennen wählbar; Langstrecken aus echten Kalendern (ab 6 h) werden automatisch zu 60 Minuten mit passendem Zeitraffer
- 🎲 Zufallswetter würfelt so viele Wetter, wie Wetter-Slots eingestellt sind; »wie Rennen« bleibt erhalten
- Rennkarten zeigen übersprungene Rennen (»⏭ übersprungen«)

### v0.1985 (01.11.2026)
- **Neues Design: Schiebeschalter** statt Häkchen – orange = an, grau = aus, der Knopf gleitet beim Umschalten (überall im Tool und im Assistenten)
- **Moderne Rechtsklick-Menüs**: dunkel, abgerundet, orange Markierung, Symbole vor den Einträgen (Meisterschaft, Tabelle, Ergebnisse, Chat, Fahrer)
- **Dunkle Titelleiste** für alle Fenster (Windows 10/11); unter Windows 11 zusätzlich oranger Fensterrahmen
- Dunkle Scrollbalken (Versuch über den Windows-Dark-Mode – bleiben je nach Windows-Version hell)
- Tabellen: Spaltenköpfe brechen nicht mehr um (»Beste Runde« wurde abgeschnitten), Spalten sind mindestens so breit wie ihre Überschrift
- »Server starten« lädt automatisch das nächste Meisterschaftsrennen, wenn das geladene schon gefahren ist
- Standard-Datum für neue Rennen ist Hochsommer (21. Juni, Südhalbkugel 21. Dezember)

### v0.198 (01.11.2026)
- Neu: eigene Seite **✎ Vorlagen** (links in der Navigation unter Monitor) – Vorlagen als Karten mit Neu, Bearbeiten, Duplizieren, Löschen und »Im Schnellrennen fahren«
- Vorlagen werden nur noch auf dieser Seite angelegt – im Schnellrennen gibt es oben nur noch »Vorlage laden«
- **Vorlagen-Modus**: Bearbeiten im Schnellrennen-Editor mit orangem Hinweis, »Vorlage speichern« / »Abbrechen«; das Schnellrennen wird so lange beiseitegelegt und kommt unverändert zurück
- **Speicher-Knöpfe rot/grün**: rot mit »●« bei ungespeicherten Änderungen, grün wenn alles gespeichert ist (Einstellungen, Schnellrennen, Vorlagen-Modus, Meisterschafts-Editor); Abbrechen fragt bei ungespeicherten Änderungen nach
- Meisterschaft Schritt 1 aufgeräumt: Infozeilen entfernt, »Renn-Setup aus« heißt jetzt **»Startwerte laden aus«**, der Rennserie-Knopf zeigt die gewählte Serie
- **GT3-Rennserien** tragen jetzt GT3 Gen1 **und** GT3 Gen2 ein
- Server-Addon heißt jetzt **TGC_Server_Manager** (vorher tgc_manager) – das alte wird beim nächsten Serverstart automatisch entfernt, Rangliste und Ergebnisse werden übernommen
- **Mouseover-Hilfen** für Navigation und die wichtigsten Knöpfe
- **Hilfe-Fenster** im abgerundeten Design, eigener Reiter **Changelog**
- **Standard-Datum Hochsommer** statt »heute«: neue Rennen bekommen den 21. Juni (Südhalbkugel wie Bathurst/Interlagos: 21. Dezember), Folgerennen +14 Tage innerhalb des Sommers – Sonne bis in den Abend. Echte Rennserien-Kalender behalten ihre Original-Termine
- Meisterschaft: Ist das geladene Rennen schon **gefahren**, lädt **»Server starten«** automatisch das nächste Meisterschaftsrennen (mit Ballast und Tabelle)
- Meisterschaft: **Rechtsklick → »Als nächstes Rennen festlegen«** – »Nächstes Rennen starten« lädt dann genau dieses Rennen; »Vormerkung aufheben« stellt die Reihenfolge wieder her
- **KI auffüllen repariert:** Der Server gibt KI nur auf freien Plätzen (KI-Plätze = Startplätze − max. Spieler). Die Option steht jetzt bei »Startfeld« bzw. »Startfeld & KI« mit Anzeige »→ 16 Plätze für KI«; sind keine Plätze frei, bietet das Tool beim Speichern an, max. Spieler zu halbieren
- **Meldungen und Eingabefenster im Design des Tools** (dunkel, abgerundet, runde Knöpfe) statt grauer Windows-Fenster – z. B. Update-Frage mit »Jetzt aktualisieren« / »Später«
- Meisterschaft: **Rechtsklick auf einen Fahrer in der Tabelle → »Ballast fürs nächste Rennen ändern …«** (gilt nur für dieses Rennen, Markierung ✎, »Ballast automatisch berechnen« nimmt es zurück)
- Ergebnisse: Sessions wieder **nach Datum sortiert** (neueste oben), Tabelle passt sich der Fensterbreite an (kein Abschneiden mehr), »Beste Runde« statt »Schnellste Runde« als Spaltenname
- Erfolgsballast richtet sich nach dem zuletzt **gefahrenen** Rennen (zeitlich), nicht nach der Kalender-Reihenfolge – wichtig bei vorgemerkten oder übersprungenen Rennen
- Meisterschaft Schritt 1: **alle Optionen wie im Schnellrennen** (Fahrhilfen, Box & Technik, Rennablauf mit »Startfeld mit KI auffüllen«, Fairness, Erweitert)
- Rennkarten zeigen jetzt auch **Training und Quali**; »Noch keine Ergebnisse« in der Tabelle nicht mehr abgeschnitten
- Schnellrennen: der gewählte Abschnitt-Reiter (Strecke & Fahrzeuge, Ablauf …) wird orange markiert
- README: »All-in-One-Lösung« und »Keine Installation nötig«


### v0.197 (31.10.2026)
- Meisterschaft: neuer Schritt **3 Fahrer** mit **Startliste** (Nr., Name, Steam-ID, Team, Ballast, Leistung, Luftwiderstand), »Aus Ergebnissen übernehmen« und »Fahrer vom Server übernehmen«
- **Feste Namen** aus der Startliste in Tabelle und Teamwertung, **Allow-Liste** (nur Fahrer aus der Startliste dürfen beitreten, Option)
- **Teamwertung**: alle Fahrer oder die besten 2 pro Rennen, Punkte bei Teamwechsel wahlweise mitnehmen; Umschalter »Teamwertung / Fahrerwertung« in der Meisterschaft
- **Erfolgsballast** in Schritt 1: »Nach dem letzten Rennen« oder »Aufbauend mit Abbau«, kg für Platz 1–3, Abbau und Höchstgewicht einstellbar; Ballast fürs nächste Rennen steht in der Tabelle, Fahrer bekommen ihn als private Nachricht
- **Balance of Performance** für alle Rennen unter Einstellungen → Spieler & VIP (Ballast, Leistung, Luftwiderstand pro Steam-ID) – über `ballastFile`, `powerScalarFile` und `dragScalarFile` des Servers
- **Eigene Klasse pro Meisterschaftsrennen** (Schritt 2)
- **Persönliche Begrüßung** mit Punktestand der Server-Rangliste und der laufenden Meisterschaft, Text mit Platzhaltern anpassbar
- **Platzhalter `{link}`** für die Willkommensnachricht, **VIP-Ankündigung** im Spiel-Chat (abschaltbar)
- **Chat**: Steam-ID im Chatlog hinter jedem Namen (auch bei Beitreten/Verlassen), Farben im Chat-Fenster (VIP Gold mit ★, Admin Orange, Server Grau), Rechtsklick: Fahrer bannen (auch wenn er schon weg ist), Steam-ID kopieren, Steam-Profil öffnen
- **Fahrer-Seite**: Spalte »Info« mit VIP, Team und Ballast

### v0.196 (31.10.2026)
- Neuer Name: **AMS2 Server Control** (`AMS2-Server-Control.exe`, ohne Versionsnummer im Dateinamen). Der Daten-Ordner `ServerManager` wird beim ersten Start automatisch zu `ServerControl` umbenannt, alte `AMS2-Server-Manager.*.txt`-Dateien ebenso
- Neu: **Hilfe-Fenster** mit Anleitung und Funktionen & Changelog, Logo, »Auf Updates prüfen« und GitHub-Link
- Neu: **automatisches Update** über GitHub-Releases (abschaltbar)
- Meisterschaft Schritt 1: **Startfeld & KI**, **Regeln & Fahrhilfen** (inkl. Boxengasse) und **Renn-Optionen** direkt einstellbar
- Meisterschaft Schritt 2: pro Rennen **Training/Quali-Dauer** (0 = aus), **bis zu 4 Wetterwechsel** im Rennen, Training und Quali mit eigener Startzeit und eigenem Wetter, **Ablauf & Wetter für alle Rennen übernehmen**
- Meisterschaft Schritt 3: **Streichresultate** und **eigene Tabelle je Klasse** bei Multiclass
- Neue Renn-Optionen (Schnellrennen und Meisterschaft): **Zeitraffer** für Tageszeit und Wetter, **Stint-Limit** und **Runden-Limit** in der Quali, **Mindest-Rang** und **Mindest-Stärke** (Online-Ruf)
- Exporte landen standardmäßig in `ServerControl\export`
- Meisterschaft Schritt 2 neu aufgeteilt: Streckenauswahl und Kalender oben, darunter Datum, Uhrzeit & Wetter sowie die Dauer
- Carbon-Hintergrund wieder entfernt

### v0.195 (31.10.2026)
- Neu: **Chat-Sprache im Spiel** einstellbar (wie das Tool, Deutsch, English) – unabhängig von der Sprache des Tools
- Neu: **Name im Chat** – eigene Nachrichten aus dem Tool erscheinen als »Admin: Hallo« (Name frei wählbar, leer = ohne)
- Neu: **Strecke bzw. Meisterschaft am Servernamen** (z. B. »TGC Server | Spa-Francorchamps 2022«), abschaltbar unter Einstellungen → Server → Anzeige
- Neu: **Boxengassen-Tempolimit** unter Regeln & Fahrhilfen (Strecken-Standard oder 40–200 km/h, Server-Wert `PitSpeedLimit`)
- Neu: **Export/Import der Einstellungen** (`.ams2settings`, Passwort nur auf Wunsch)
- Neu: **Export/Import von Meisterschaften** (`.ams2champ`) mit Fortschritt, Ergebnissen und Strafen oder als frische Meisterschaft; vorhandene werden nie überschrieben, sondern unter anderem Namen gespeichert
- Meisterschafts-Editor Schritt 1 neu: Setup gilt sofort (kein »Übernehmen« mehr), eigener Kasten **Fahrzeuge** mit Klassen, Multiclass, max. Autos pro Klasse und festem Auto
- Neu: **Carbon-Hintergrund** in Kopfleiste, Navigation, Fußleisten und Assistenten (abschaltbar)
- Schnellrennen, Einstellungen und Meisterschafts-Editor passen sich der Fensterbreite an – kein seitliches Scrollen mehr
- Rennserien-Knopf im Schnellrennen kompakter neben den Vorlagen-Knöpfen
- Rotation (`sms_rotate`) entfernt; eine noch aktive Rotation wird beim nächsten Speichern aus der server.cfg genommen

### v0.194 (31.10.2026)
- Neu: **Rennserien** im Schnellrennen und im Meisterschafts-Editor, Auswahl im modernen Look (Karten, Kategorien GT3 / Langstrecke / Markenpokale / Klassiker)
- Eine Rennserie stellt die Klassen automatisch ein – auch Multiclass: IMSA 2026 (LMDh, LMP2, GT3), IMSA DPi 2019 (DPi, LMP2, GTE, GT3), WEC 2026 (LMDh, GT3), Le Mans Series 2005 (LMP1, LMP2, GT1, GT2), FIA GT 2005 (GT1, GT2), Porsche Supercup, Lamborghini Super Trofeo, DTM Gruppe A sowie GT World Challenge, DTM, GT Masters, IGTC und IMSA GTD (GT3)
- Neue echte Kalender: IMSA 2026, IMSA 2019, WEC 2026, Le Mans Series 2005, FIA GT 2005, Porsche Supercup 2026, Super Trofeo Europe 2026, DTM 1991 und 1992
- Neu: Streckenfilter »Nur zur Klasse passende Strecken« (Schnellrennen) bzw. »Passend zur Klasse« (Meisterschaft): Art der Strecke und Epoche der Autos werden berücksichtigt
- WEC 2026 nutzt LMDh statt der AMS2-Klasse »Hypercars« (das sind Straßen-Supersportwagen)
- Fix: VIR wird in den Kalendern als volle Strecke (Full) statt Patriot eingetragen, Suzuka-Ersatz ist jetzt Kansai GP

### v0.193 (31.10.2026)
- Fix: Einrichtungs- und Start-Assistent öffnen sich nur noch beim allerersten Start automatisch – auch wenn sie abgebrochen werden. Danach gibt es sie über Einstellungen → Allgemein bzw. Experten. (Ausnahme: Wird gar kein Server gefunden, fragt der Einrichtungs-Assistent weiterhin nach.)
- Die alte Willkommensmeldung nach einem abgebrochenen Start-Assistenten entfällt
- Merker-Datei `AMS2-Server-Manager.state.txt` neben dem Tool

### v0.192 (31.10.2026)
- Neu: Englische Übersetzung der kompletten Oberfläche, aller Meldungen und beider Assistenten
- Sprachwahl Deutsch/English unter Einstellungen → Allgemein und beim ersten Start im Einrichtungs-Assistenten (Windows-Sprache vorausgewählt)
- Chat-Nachrichten im Spiel (Addon) in der gewählten Sprache
- Englische README (`README_AMS2-Server-Manager_v0.193_EN.md`)

### v0.191 (30.10.2026)
- Neu: Start-Assistent für Einsteiger im modernen Look (8 Schritte, Karten-Auswahl, Erklärungen, sinnvolle Vorauswahl)
- Einrichtungs-Assistent: SteamCMD liegt neben dem Server-Ordner, Standardziel ist `<Tool-Ordner>\Server`
- Einrichtungs-Assistent: automatische Wiederholung bei „Missing configuration“, Server in Unterordnern des Tools werden gefunden, Fenster passt sich der Bildschirmhöhe an (kein Scrollen), Info-Hinweise blau, DS-Lite-Hinweis gelb und ganz unten, Abbrechen mit klarer Meldung
- Fix: Absturz in Schritt 3 (Netzwerk) des Einrichtungs-Assistenten
- Fix: Monitor zeigt CPU und RAM des Servers richtig an

### v0.19 (30.10.2026)
- Neu: Einrichtungs-Assistent im modernen Look (Schritt-Anzeige, Auswahlkarten, runde Knöpfe, Fortschrittsbalken)
- Server-Suche in allen Steam-Bibliotheken; auch bei einem Fund wird gefragt: benutzen, neu per SteamCMD installieren oder Ordner wählen
- Neuinstallation per SteamCMD (anonym, App 1338040) mit Fortschritt; Daten können in die neue Installation übernommen werden
- SteamCMD liegt neben dem Server-Ordner (`steamcmd`); Standard-Zielordner ist `<Tool-Ordner>\Server`
- Automatische Wiederholung (bis zu 3-mal) bei „Missing configuration“ und Verbindungsproblemen, App-Daten werden vorher geladen
- Netzwerk-Check: lokale IPv4, Ports (zum Kopieren), IPv4-Hinweis, feste IP, DS-Lite/CGNAT-Prüfung per Fritzbox-UPnP, Bind-IP, Firewall
- Neu unter Experten: »Server aktualisieren« per SteamCMD
- Ein gespeicherter Server-Ordner (path.txt) hat jetzt Vorrang vor dem Ordner neben dem Tool
- Fix: Monitor zeigt CPU und RAM des Servers wieder richtig an (Variable wurde überschrieben)

### v0.18 (30.10.2026)
- Schnellrennen im modernen Karten-Look wie die Meisterschaft: Strecken und Autos als Karten mit orangem Rahmen für die Auswahl
- Neue Rennkarte oben als Zusammenfassung (Strecke, Fahrzeuge, Sessions, Datum, Uhrzeit, Wetter, Wertung), aktualisiert sich sofort
- »Autos in der Auswahl« als aufgeräumte Liste mit Klassen-Überschriften statt Textfeld

### v0.172 (30.10.2026)
- Fix: Beim Start erschien ein Fenster mit „True“, sobald ein VIP eingetragen war
- Fix: Startfehler „<#“ (doppelte Kodierungs-Kennung am Dateianfang) behoben

### v0.171 (30.10.2026)
- Fix: Der Admin-Chat zeigt jetzt Spieler-Nachrichten, Server-Antworten (z. B. auf `!rank`), Willkommensnachrichten sowie Beitreten/Verlassen an. Vorher kam nichts an, weil das Tool die Ereignisse des Servers falsch einsortiert hat
- Fix: Beim Beitreten wird der richtige Spielername angezeigt
- Session-Wechsel (Training, Qualifying, Rennen) erscheinen im Chat

### v0.17 (30.10.2026)
- Neu: Rennleitung. Rechtsklick auf einen Fahrer im Ergebnis → Strafe vergeben: Punktabzug, Zeitstrafe oder Disqualifikation, mit Pflicht-Begründung und optionaler Chat-Meldung
- Bestrafte Fahrer rot mit ⚑ und Tooltip, in der Meisterschaftstabelle z. B. „18 (−5)“
- Strafenliste gesamt (Ergebnisse) und pro Meisterschaft, Strafen lassen sich aufheben
- Strafen zählen in Meisterschaft, Statistik, Saison und (nach dem nächsten Speichern) bei `!rank`/`!top`
- Kontextmenü im Meisterschaftskalender: „Ergebnis anzeigen“ für gefahrene Rennen

### v0.164 (30.10.2026)
- Der Servername steht jetzt groß oben links und in der Titelleiste (auch in Taskleiste und Alt+Tab); er passt sich nach dem Speichern sofort an
- Toolname und Version stehen klein links unten unter »Einstellungen«

### v0.163 (30.10.2026)
- Meisterschaften: Renndauer pro Rennen wahlweise in Runden, Minuten oder »wie im Setup«
- Neuer Knopf »Dauer für alle Rennen übernehmen«
- Schritt 2 (Strecken) kompakter, passt jetzt ohne Scrollen auf kleinere Bildschirme
- Das Reifen-Icon erscheint auch oben links in der Titelleiste
- Ältere Meisterschaften werden automatisch übernommen (Langstrecken bleiben in Minuten)

### v0.162 (28.10.2026)
- Fehler beim Speichern einer Meisterschaft behoben (»System.Object[] … Int64«)
- Eigene Punkte einer Meisterschaft werden jetzt richtig übernommen (vorher fielen sie auf die Standardwerte zurück)
- Das Zeichen »&« wird jetzt auch in Gruppen-Überschriften angezeigt

### v0.161 (28.10.2026)
- Upload und Download: neue Option »unbegrenzt«, als Standard eingeschaltet
- Neuer Meisterschafts-Kalender »Langstrecken-Klassiker« (2 h bis 24 h, Rennen nach Zeit)
- Renndauer pro Rennen bis 1440 Minuten; Langstrecken werden im Kalender in Stunden angezeigt

### v0.16 (28.10.2026)
- Neu: **Meisterschaften** mit Kartenübersicht, Editor in vier Schritten und eigener Tabelle (Gold, Silber, Bronze)
- Rennkalender per **Drag & Drop**: Strecken hineinziehen, Reihenfolge ändern, herausziehen; pro Rennen Datum, Startzeit, Wetter und Renndauer
- **Kalender echter Rennserien** 2022–2026 (GT World Challenge Europe, DTM, ADAC GT Masters, IMSA GTD, Intercontinental GT Challenge) mit Ersatzstrecken für Kurse, die AMS2 nicht hat
- Eigene Punkte pro Meisterschaft
- Großer Knopf **»Nächstes Rennen starten«** (auch in der Übersicht); gefahrene Rennen werden automatisch abgehakt
- Rechtsklick auf ein Rennen: jetzt starten, wiederholen, als gefahren markieren
- Ergebnisse zeigen, zu welcher Meisterschaft ein Rennen gehört; `!info` nennt die Meisterschaft
- Streckennamen wie »Nurb_GP_2020« werden lesbar angezeigt (»Nürburgring GP 2020«)

### v0.151 (27.10.2026)
- Der Server legt die Strecke jetzt immer fest; das Häkchen »Keine feste Strecke« ist entfernt. Ohne gewählte Strecke lässt sich kein Rennen starten
- Anzeige »Host wählt die Strecke« korrigiert: Solange niemand auf dem Server ist, zeigt das Tool die eingestellte Strecke
- Übersicht bei Multiclass repariert (Klassen, Session und Spieler wurden nicht angezeigt)
- Das Zeichen »&« wird auf Knöpfen und Überschriften wieder angezeigt
- Symbole in der Navigation funktionieren jetzt auf jedem Windows (vorher teils leere Kästchen)

### v0.15 (27.10.2026)
- Neue Punktevergabe unter Einstellungen → Wertung & Punkte: Platz 1 bis 20 mit je einem Kästchen, Standard 25 bis 1
- Extrapunkte für Pole-Position (Qualifying) und schnellste Runde (Rennen), jeweils abschaltbar
- Platzierung geht vor: Extrapunkte überholen nie den Vordermann
- Neu: »Neue Saison starten« setzt die Rangliste auf null, Statistik standardmäßig für die aktuelle Saison
- Schnellrennen: neuer Abschnitt »Wertung« mit »Wertung aktivieren« (aus = Spaßrennen ohne Punkte)
- Ergebnisse zeigen die Spalte »Extra« (Pole, schnellste Runde); KI ist standardmäßig ausgeblendet
- `!info` im Chat nennt die Wertung, `!rank` zählt die Extrapunkte mit
- Rotation aus dem Schnellrennen entfernt, sie steht jetzt unter Einstellungen → Experten; eine alte Rotation wird einmalig ausgeschaltet

### v0.14 (27.10.2026)
- Neue Seite **Schnellrennen** in der Navigation: das komplette Renn-Setup übersichtlich untereinander, Vorlagen oben, Sprungknöpfe zu den Abschnitten und unten der große Knopf **Rennen starten**
- Neuer Menüpunkt **Meisterschaften** (Inhalt folgt in einer der nächsten Versionen)
- Einstellungen aufgeräumt: senkrechte Liste mit sieben Seiten (Server, Netzwerk, Willkommen & Chat, Spieler & VIP, Wertung & Punkte, Leistung & Energie, Experten), alles einspaltig und luftiger
- Presets heißen jetzt Vorlagen; die Rotation steht im Schnellrennen
- »Live übernehmen« steht jetzt im Schnellrennen, »Listen laden« unter Experten
- Rennen starten fragt nach, wenn Spieler online sind

### v0.13 (26.10.2026)
- Fehler beim Start behoben (»NULL kann nicht in System.Drawing.Color konvertiert werden«)
- Neues Layout in Schwarz-Orange mit besserem Kontrast und etwas größerer Schrift
- Navigation links: großer Knopf Server starten/stoppen, Neustart, Seiten Übersicht, Fahrer, Chat, Ergebnisse, Monitor und Einstellungen
- Chat und Fahrerliste sind jetzt Seiten im Hauptfenster statt eigener Fenster
- Kopfleiste mit Status, Strecke, Session, Spielern und Balken für CPU, RAM, Upload und Ping
- Neu: Übersicht mit Karten und Live-Reihenfolge (KI ausgeblendet, per Häkchen einblendbar)
- Neu: Monitor mit Rundinstrumenten (CPU, RAM, Upload, Download, Pakete/s, Ping), Verlaufskurve und Höchstwerten
- Neu: Wetter und Startzeit für Training, Quali und Rennen einzeln, mit »wie Rennen« und »Echtes Wetter«. Startzeit als Uhrzeit (z. B. 15:00 Uhr). QualifyDateHour aus den Experten-Attributen wird übernommen
- Neu: Einstellungen → Erweitert mit Tick-Rate, Priorität für Server und Tool, Energiesparen verhindern, Energiesparplan Höchstleistung, Laptop-Deckel-Prüfung und Leitungskapazität
- Neu: Knopf »Diagnose speichern« für die Fehlersuche (z. B. wenn der Chat nicht ankommt)
- Max. Spieler wird automatisch auf die Größe des Grids begrenzt
- Flags-Zahl nach Einstellungen → Erweitert verschoben
- KI-Fahrer in Tabellen besser lesbar
- Vorsicht beim Stoppen und Neustarten: Rückfrage, wenn Spieler online sind

### v0.121 (25.10.2026)
- Schadensstärke (Niedrig/Mittel/Hoch/Maximal) steht jetzt im Tab »Fahrhilfen & Regeln« direkt unter »Schaden« statt bei den Renn-Optionen

### v0.12 (25.10.2026)
- Neu: Admin-Chat-Fenster (mitlesen, an alle oder privat schreiben, Verlauf als Textdatei)
- Neu: Fahrerliste mit Rechtsklick-Menü: anschreiben, kicken, bannen (1 h / 24 h / dauerhaft), VIP. Chat-Hinweis 5 Sekunden vorher
- Neu: Sperrliste für dauerhafte Banns in der server.cfg, mit „Entbannen“
- Neu: Knopf „Nächste Session“
- Neu: Renn-Optionen: Pflicht-Boxenstopps, Reifenwechsel-Pflicht, Tank-Verbot, Boxenstopp-Steuerung, fliegender Start, Einführungsrunde, Startaufstellung, Extra-Runde, Full Course Yellow, geplante FCY, Streckenzustand, private Quali, Schadensstärke, Strafen für Boxenlinie/Durchfahrt, erlaubte Abkürzungen
- Neu: Server-Addon „tgc_manager“ mit MOTD, Chat-Befehlen (!rank, !top, !best, !record, !info, !next, !help), Ergebnis-Aufzeichnung, Rangliste, reservierten Plätzen und Klassen-Limit
- Neu: Tab „Ergebnisse“ (Training, Quali, Rennen; Gesamt oder pro Klasse; 75-%-Regel; CSV-Export) mit dauerhaftem Archiv
- Neu: Tab „Statistik“ mit Top-Fahrern, Punkten, Rundenrekorden und Fahrerprofil
- Neu: Tab „Chat & Addon“ für MOTD, Chat-Befehle, Wertung, VIP-Liste und Klassen-Limit
- DriveThroughPenalty und AllowedCutsBeforePenalty werden aus den Experten-Attributen in die neuen Renn-Optionen übernommen

### v0.11 (25.10.2026)
- Strecken, Autos und Klassen werden immer mit Namen angezeigt statt mit IDs, auch ohne laufenden Server (230 Strecken, 280 Autos, 109 Klassen aus der `DedicatedServerCmd.exe`)
- Schaden, Reifenverschleiß, Sprit, Strafen, Kameras und Wetter sind sofort auswählbar, mit deutschen Namen
- Streckeninfos (Land, Länge, max. Grid, DLC) und Auto-DLC kommen jetzt direkt vom Server
- Flags auf Stand der Server-Version: ALLOW_VEHICLE_RESET (2097152) statt GHOST_GRIEFERS, neu DISABLE_TRACKSIDE_OBJECT_COLLISIONS (8192)
- Unbekannte IDs werden als „Unbekannte Strecke / Auto / Klasse“ markiert

### v0.10 (25.10.2026)
- Erste Version
- Start, Stopp, Neustart, Statusanzeige mit Spielerliste, Live-Log
- Alle Server-Einstellungen inklusive Bind-IP und Ports
- Strecken- und Autoauswahl mit Daten aus dem AMS2-Wiki (259 Autos, 210 Layouts), Filter und Suche
- Fahrzeug-Modi: freie Wahl, eine Klasse, Multiclass bis 4 Klassen, festes Auto
- Flags als Häkchen mit automatischer Berechnung, auch negative Werte (COOLDOWNLAP)
- Presets und Rotation (`sms_rotate`)
- Übernahme der vorhandenen `server.cfg` beim ersten Start, automatische Backups
