# Sicherheit

Dieses Repository enthält nur die öffentliche Webseite von Tabellenheld (Ordner `docs/`, GitHub Pages), Pinterest-Bilder und Videos. Es enthält keine Kundendaten, keine Passwörter und keine Zugangsschlüssel.

## So funktionieren die Bonus-Apps

- Kein Login, kein Server, keine Datenbank, kein Chatbot.
- Alle Eingaben, Fotos und PDFs bleiben im Browser auf dem Gerät der Nutzer (localStorage und IndexedDB).
- Die Texterkennung (pdf.js, Tesseract.js) liegt selbst gehostet unter `docs/app/ocr/` und läuft lokal. Es werden keine Daten an fremde Server geschickt.
- Jede App hat eine Schutzregel (Content-Security-Policy), die nur Dateien von der eigenen Adresse erlaubt.

## Sicherheitslücke melden

Bitte nicht öffentlich als Issue posten, sondern per E-Mail an **meintabellenheld@gmail.com** mit dem Betreff „Sicherheit“. Wir antworten in der Regel innerhalb von 7 Tagen.
