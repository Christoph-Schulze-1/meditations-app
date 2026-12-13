# Meditations-App Roadmap

**Stack**: eine Web-App (HTML + JavaScript, ohne fremde Pakete), Ordner `docs/`, GitHub Pages
**Stand**: 13.12.2026, Fassung v6 live unter https://christoph-schulze-1.github.io/meditations-app/ (per curl geprüft 13.12.2026, sw.js zeigt v6). Seit v5 keine Erinnerungstöne mehr, alle Töne tief (260 Hz). Christoph 13.12.2026: „Ton ist gut“.
**Archiv**: `roadmap-ARCHIV.md` (volle Historie, nur per grep)
**Nur für Christoph privat.** Eigener Code, nichts aus der TM-App übernommen.

## Ziel
- Optional 2 oder 5 Minuten Atmen (nur Ton am Anfang und Ende), dann 20 Minuten Meditation.
- Seit v5 (Christoph 13.12.2026: „Mitteltöne heraus“) keine Erinnerungstöne mehr.
- Je EIN tiefer Ton (260 Hz, früherer Erinnerungsklang): Anfang, Ende der Meditation, Ende der 3 Minuten Entspannen. Mit Atmen zusätzlich einer am Start des Atmens.

## Entscheidungen (Grilling 26.11.2026)
- Web-App statt echter iPhone-App: läuft dauerhaft ohne Entwicklerkonto und ohne Neu-Aufspielen.
- Signal nur als leiser Ton (Augen sind zu, Web-Apps können auf dem iPhone nicht vibrieren).
- iPhone darf sich sperren: Die ganze Sitzung wird beim Tippen als EINE Audiodatei (WAV, 16 kHz, 43-52 MB im Speicher, gemessen 27.11.2026) erzeugt und abgespielt.
- Atemübung ohne Führung, nur Start- und Endton.
- ~~Erinnerung leicht versetzt~~: seit v5 (13.12.2026) keine Erinnerungstöne mehr.
- Klang: sehr kurze Klangschale, am Computer erzeugt (keine fremden Klänge).
- Ort: GitHub Pages.

## Geprüft
- v6 (13.12.2026): Hinweistext und „Stopp“ heller (#7d868e, Kontrast 5,7:1 auf Schwarz, vorher etwa 2,6:1 und 1,9:1). Christoph 13.12.2026: „Ton ist gut, Schrift heller“.
- v5 (13.12.2026) mit node gemessen: Töne bei Minute 0 / 20 / 23 (ohne Atmen), 0 / 2 / 22 / 25 (2 Min), 0 / 5 / 25 / 28 (5 Min). Keine Erinnerungstöne mehr.
- 26.11.2026 (Fassung v1): Zeitpunkte der Töne in allen 3 Varianten gemessen (Stillephasen mit ffmpeg): stimmen.
- Pegel (bis v4): Start -8 dB, Erinnerung -22 dB, Ende -9 dB. Seit v5 Start 0,45 und Ende 0,40 (Code-Werte), keine Erinnerung.
- Erinnerung seit v3 tiefer: Grundton 347 Hz statt 520 Hz (Christoph 26.11.2026: „etwas leiser, tiefere Klangschale“). Seit v4 noch tiefer: 260 Hz, eine Oktave unter dem Startton (Christoph 27.11.2026: „deutlich tiefer“). Bis v4 blieben Start- und Schlusston bei 520 Hz. Seit v5 (13.12.2026) sind alle Töne 260 Hz.
- v4 (27.11.2026) in allen 3 Varianten im Browser gemessen: 2 Töne bei Minute 20,00 und 20,07, 3 Töne bei Minute 23,00 / 23,07 / 23,13. Anzeige zeigt „Entspannen“ mit Restzeit. Datei jetzt 43-52 MB.
- Knöpfe (alle 3 Starts, Stopp, „zuletzt gewählt“) in Chrome durchgeklickt: laufen.
- Akku/Wärme (Christophs Eindruck nach dem Probelauf): Im Code kein Stromfresser gefunden. Gemessen in Chrome am Mac: Audio erzeugen 80 ms, ein Timer-Schritt 0,003 ms, Browser-Last beim Abspielen wie im Ruhezustand (rund 6 %). Am iPhone selbst nicht gemessen.

## Offen
- [ ] Test auf dem iPhone: läuft der Ton bei gesperrtem Bildschirm aus der Startbildschirm-App weiter? Plan B: Bildschirm bleibt schwarz an (Wake Lock).
- [ ] Akku/Wärme: am iPhone unter Einstellungen > Batterie nachsehen, wie viel Prozent die App (oder Safari) nach einem Durchgang zeigt und ob „Bildschirm an“ oder „Hintergrund“ dabeisteht. Erst danach etwas umbauen.
- [ ] Schrift auf dem iPhone bestätigen: Timer (26.11. heller), Hinweistext und „Stopp“ (13.12. heller, v6).

## Hinweis
Der Ordner wurde aus der alten Vorlage `ai-os-main` angelegt (englische CLAUDE.md, Skill-Kopien in `local-only/`), nicht aus `ai-os-christoph`.

## Regeln
- Repo ist ÖFFENTLICH (GitHub Free erlaubt Pages nur so, 26.11.2026). Nichts Privates in Repo-Dateien schreiben.
- Bei jeder Änderung an `docs/` die `VERSION` in `docs/sw.js` erhöhen, sonst zeigt das iPhone die alte Fassung. Die neue Fassung erscheint erst beim zweiten Öffnen.
- Ein Push auf `main` ist der Livegang (GitHub Pages aus `docs/`). Danach per curl prüfen, ob `sw.js` die neue VERSION zeigt (dauert bis etwa 1 Minute).
- Töne nach jeder Klang-Änderung messen (eingeführt 27.11.2026, Anlass: Töne zweimal geändert): `docs/index.html` per `file://` in Chrome öffnen, `buildSession(n)` auswerten (Pegel und Grundton je Ton). Genauer Weg: Archiv, Session 2.
- Akku/Wärme: erst die Zahl vom iPhone, dann umbauen (27.11.2026, Anlass: im Code war kein Stromfresser zu finden).

## Letzte Session
- 13.12.2026 (Session 3): Erinnerungstöne entfernt. Je ein tiefer Ton (260 Hz) am Anfang, am Ende der 20 Minuten und am Ende der 3 Minuten Entspannen (v5). Christoph: „Ton ist gut“. Hinweistext und „Stopp“ heller (v6). Frage zum Teilen beantwortet (Link schicken, Safari > Zum Home-Bildschirm). Details: Archiv, Session 3.

## Letzte Übergabe
```
Übergabe aus der Session vom 13.12.2026 (Meditations App):
Woran wir waren: Meditations-Web-App, Fassung v6 live: https://christoph-schulze-1.github.io/meditations-app/
Neu in dieser Session: Erinnerungstöne raus. Je 1 tiefer Ton (260 Hz) am Anfang, nach 20 Min und nach den
3 Min Entspannen (mit Atmen zusätzlich am Start des Atmens). Christoph: „Ton ist gut“. Hinweistext und „Stopp“ heller (v6).
Zuerst lesen: tracked/docs/roadmap.md
Als Nächstes / offen:
- Schrift am iPhone bestätigen: Timer, Hinweistext, „Stopp“ (v6).
- iPhone-Test: „Ohne Atmen“, iPhone sperren, läuft der Ton weiter? Sonst Plan B Wake Lock.
- Akku/Wärme: Zahl vom iPhone fehlt (Einstellungen > Batterie). Erst danach umbauen.
Prüfer: Tonzeiten mit node gemessen (0/20/23, 0/2/22/25, 0/5/25/28 Min); Kontrast 5,7:1 berechnet;
live per curl geprüft (sw.js v6). Ton am iPhone: von Christoph bestätigt. Schrift am iPhone: ungeprüft.
```
