# Aambit – Website zum Spielen und Lernen

Eine einzelne Datei (`index.html`), die alles enthält: Schach gegen den Computer
oder zu zweit, ein Lernbereich mit kleinen Beispielbrettern und Taktikaufgaben.
Keine Bibliotheken, keine Anmeldung, keine Server – läuft komplett im Browser.

## Was drin ist

**Spielen**
- gegen den Computer in drei Stärken (Leicht / Mittel / Schwer) oder zu zweit
- alle Regeln: Rochade, En passant, Umwandlung, Schach, Matt, Patt, Remis
- Zugliste in deutscher Notation (K D T L S), Zug zurück, Brett drehen, Tipp
- **Vorausdenken üben**: Der Computer hält seinen Zug zurück, bis du geraten hast,
  wohin er zieht. Dazu ein Zähler, wie oft du richtig lagst.
- **Coach**: Nach jedem Zug wird er mit dem besten Zug verglichen. Unter dem Brett
  steht dann zum Beispiel „Ungenau – besser war Sc3“ oder „Das kostet Material“.

**Lernen**
- 8 kurze Lektionen: Ziel, Figuren, Sonderregeln, Schach/Matt/Patt,
  Eröffnungsprinzipien, Taktik (Gabel, Fessel), vorausschauendes Denken, Notation
- jede Figur mit einem Brett, das alle erlaubten Züge als Punkte zeigt

**Taktik**
- 6 Aufgaben (Matt in 1, Gabel, Fessel) mit Hinweis nach dem zweiten Fehlversuch
- gelöste Aufgaben werden im Browser gespeichert

Dunkles Design über den Mond oben rechts, hell/dunkel wird ebenfalls gespeichert.

## Online stellen mit GitHub Pages

1. Auf [github.com](https://github.com) ein kostenloses Konto anlegen (falls noch keins da ist).
2. Oben rechts **+ → New repository**. Name z. B. `aambit`, **Public**, dann **Create repository**.
3. Im leeren Repository auf **uploading an existing file** klicken, `index.html`
   hineinziehen, unten **Commit changes**.
4. **Settings → Pages** (linke Spalte). Bei *Source* „Deploy from a branch“ wählen,
   Branch `main`, Ordner `/ (root)`, dann **Save**.
5. Ein bis zwei Minuten warten, Seite neu laden. Oben auf der Pages-Seite steht dann
   die Adresse: `https://DEIN-NAME.github.io/aambit/`

Später ändern: Datei im Repository öffnen → Stift-Symbol → ändern → Commit.
Die Seite ist nach etwa einer Minute aktualisiert.

## Ohne GitHub

- **Lokal:** `index.html` doppelklicken. Alles funktioniert, auch der Fortschritt.
- **Schnell online:** [app.netlify.com/drop](https://app.netlify.com/drop) öffnen und
  die Datei ins Fenster ziehen. Gibt sofort eine Adresse (kostenloses Konto nötig,
  wenn die Seite bleiben soll).

## Technischer Hinweis

Die Schachlogik ist selbst geschrieben (Zuggenerierung, Bewertung, Suche mit
Alpha-Beta). Die Zuggenerierung ist mit Perft-Tests gegen bekannte Referenzwerte
geprüft. Auf „Schwer“ rechnet der Computer 4 Halbzüge tief, das dauert auf einem
Laptop meist unter einer Sekunde.
