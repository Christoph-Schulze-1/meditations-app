# Meditations-App Archiv

Volle Historie, wird nur ergänzt, nie gekürzt.

## Session 1, 26.11.2026
- Grilling (6 Fragen): Web-App statt echter App (dauerhaft ohne Entwicklerkonto), Signal als leiser Ton, iPhone darf sich sperren (ganze Sitzung als eine WAV-Datei), Atmen ohne Führung nur mit Start-/Endton, Erinnerungen um Minute 5/10/15 je ±60 s zufällig, sehr kurze Klangschale (selbst erzeugt, f0 520 Hz, 4 unharmonische Teiltöne), Ort GitHub Pages.
- Nachbau mit eigenem Code. Auslesen einer fremden App wurde abgelehnt (Kopierschutz, § 95a UrhG).
- Gebaut: `docs/index.html` (Oberfläche + Audio-Erzeugung, WAV 16 kHz mono, 39-49 MB je Sitzung), `docs/sw.js` (offline), Manifest, Symbole (Ring, mit ffmpeg erzeugt).
- Gemessen: Tonzeitpunkte in allen 3 Varianten mit ffmpeg silencedetect, stimmen (Beispiel ohne Atmen: Erinnerungen bei 6,03 / 10,17 / 14,24 min). Pegel: Start -8 dB, Erinnerung -19,5 dB, Ende -9 dB.
- GitHub Pages im privaten Repo abgelehnt (HTTP 422, Tarif Free). Repo auf öffentlich gestellt, gitleaks 0 Funde. Seite live, alle Dateien HTTP 200.
- Danach Timer-Schrift heller (#a7b0b8, Phase #7d868e), sw VERSION v2.
- Nicht geprüft: Knöpfe im Browser (Test-Browser belegt), Ton bei gesperrtem iPhone.
- Ordner stammt aus der alten Vorlage `ai-os-main`, nicht `ai-os-christoph`.

## Session 2, 26.11.2026
- Anlass: Christoph hatte nach dem Probelauf den Eindruck, das iPhone werde warm und verliere viel Akku.
- Code geprüft und in Chrome am Mac gemessen: Audio erzeugen 80 ms (46,3 MB, Fall 5 Min Atmen), ein Timer-Schritt 0,003 ms (läuft 2-mal je Sekunde), Last des Browsers beim Abspielen rund 6 % und damit wie im Ruhezustand. Kein Stromfresser im Code gefunden. Am iPhone (Safari) nicht gemessen, Ursache dort offen.
- Erinnerungstöne auf Christophs Wunsch leiser und tiefer: `VOL_REMINDER` 0,12 → 0,09 (gemessen -22 dB statt -19,5 dB), eigener Grundton `F0_REMINDER` 347 Hz (vorher 520 Hz). Start- und Schlusston unverändert (520 Hz, -8 / -9 dB). sw VERSION v3.
- Knöpfe in Chrome durchgeklickt: alle 3 Starts, Stopp und die Markierung „zuletzt gewählt“ laufen.
- Fortsetzung 27.11.2026, Christophs Wunsch: Erinnerungstöne „deutlich tiefer“ (`F0_REMINDER` 347 → 260 Hz, Pegel -22,2 dB). Neu: 3 Minuten Entspannen nach der Meditation (`REST_MIN`). Meditation endet mit 2 Tönen (`MED_END_STRIKES`), das Entspannen mit 3 Tönen (`REST_END_STRIKES`). Anzeige: Phase „Entspannen“ mit Restzeit. Im Browser gemessen (alle 3 Varianten): Töne bei Minute 20,00 / 20,07 und 23,00 / 23,07 / 23,13 ab Meditationsstart, Datei 42,6 / 46,3 / 51,8 MB, Dauer ohne Atmen 23,28 min. sw VERSION v4.
- Live-Prüfung 27.11.2026: `sw.js` auf GitHub Pages zeigt VERSION v4, `index.html` enthält `REST_MIN = 3`, `F0_REMINDER = 260` und „Entspannen“ (per curl gelesen).
- Messweg für Töne (ohne ffmpeg): `docs/index.html` per `file://` in Chrome öffnen, `buildSession(n)` aufrufen, die WAV-Daten ab Byte 44 als Int16 lesen, je Ton Spitzenpegel und Grundton (Goertzel, 150-700 Hz) bestimmen. Gegenprobe an der alten Live-Fassung v2 ergab -19,5 dB und 520 Hz, wie in Session 1 mit ffmpeg gemessen.
- Akku-Frage bleibt offen: Christoph hat die Zahl aus Einstellungen > Batterie noch nicht genannt. Nichts umgebaut.
- Handover 27.11.2026: Roadmap bereinigt (Stand-Zeile, Dateigröße 39-49 MB → 43-52 MB, „Letzte Session“ auf diese Session gekürzt). Projekt als privat auf die Ausschlussliste des Routers gesetzt (stand dort als „Zeile fehlt“). Memory-Ordner bleibt leer: alles Dauerhafte steht in der Roadmap.
- Ersetzter Übergabe-Block aus Session 1 (wörtlich):
```
Übergabe aus der Session vom 26.11.2026 (Meditations App):
Woran wir waren: Meditations-Web-App gebaut und live: https://christoph-schulze-1.github.io/meditations-app/
(Ordner docs/, eine Datei index.html mit Audio-Erzeugung, sw.js für offline). Timer-Schrift heller (sw VERSION v2).
Zuerst lesen: tracked/docs/roadmap.md
Als Nächstes / offen:
- iPhone-Test: „Ohne Atmen“, iPhone sperren, kommt die leise Erinnerung um Minute 5 (±1)? Sonst Plan B Wake Lock.
- Helligkeit der Timer-Schrift auf dem iPhone bestätigen.
- Klang/Lautstärke nach erstem Durchgang anpassen.
- Knöpfe im Browser einmal durchklicken.
Prüfer: Tonzeitpunkte und Pegel mit ffmpeg/Python gemessen (stimmen); Seite und alle Dateien HTTP 200. Knöpfe und Sperrbildschirm: ungeprüft.
Hinweis: Repo öffentlich (GitHub Free), nichts Privates hineinschreiben.
```

## Session 3, 13.12.2026
- Christoph: „Mitteltöne heraus, die Art der Mitteltöne für Anfangs- und Endtöne“. Umgesetzt in v5: Erinnerungstöne (Minute 5/10/15) entfernt. F0 jetzt 260 Hz für alle Töne. Je EIN Ton am Anfang, am Ende der Meditation und am Ende der 3 Minuten Entspannen (vorher 2 und 3 Töne). Mit Atmen bleibt der Ton am Start des Atmens. Lautstärke NICHT übernommen (Erinnerung war 0,09, zu leise für Start/Ende): Start 0,45, Ende 0,40.
- Gemessen mit node (buildSession, Einsätze über Pegel): ohne Atmen Minute 0/20/23, 2 Min 0/2/22/25, 5 Min 0/5/25/28. Christoph am iPhone: „Ton ist gut“.
- Design-Prüfer meldete wenig Kontrast bei Hinweistext (#4b535a, etwa 2,6:1) und „Stopp“ (#3a4148, etwa 1,9:1). Christoph: „Schrift heller“. v6: beide #7d868e (5,7:1 auf Schwarz), Stopp-Rand #2a3138.
- v5 und v6 gepusht, live per curl geprüft (sw.js v6).
- Frage „wie teilen?“: Link schicken, in Safari Teilen > Zum Home-Bildschirm. Link enthält Christophs GitHub-Namen; App läuft lokal, keine Daten zwischen Nutzern.
