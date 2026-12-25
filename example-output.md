# Demo: MFA-Bewerbungen in einer fiktiven Arztpraxis

## Testeingabe

Eine fiktive Hausarztpraxis bekommt pro Woche etwa 15 Bewerbungen für MFA-Stellen per E-Mail. Die Praxismanagerin prüft die Unterlagen auf Vollständigkeit, überträgt die notwendigen Angaben in eine Bewerberliste in Airtable und schreibt eine Eingangsbestätigung. Das dauert pro Bewerbung 8–12 Minuten. Ziel sind ein vorbereiteter Eintrag und ein Antwortentwurf, die das Team prüft. Kein automatischer Versand und keine Bewerberbewertung.

## Illustrative Zielausgabe

Diese Beispielausgabe wurde zur Dokumentation formuliert; sie ist kein unveränderter Mitschnitt eines Workflow-Laufs.

### 1. Die drei größten Zeitfresser
- E-Mails öffnen und Unterlagen auf Vollständigkeit prüfen.
- Angaben manuell in die Bewerberliste übertragen.
- Eine ähnliche Eingangsbestätigung wiederholt verfassen.

### 2. Schnellster wirksamer Automatisierungsschritt
Angaben und Eingangsbestätigung aus einem Testtext vorbefüllen. Das spart Tippaufwand und lässt das Team fehlende oder falsche Angaben korrigieren.

### 3. Konkreter n8n-Workflow-Vorschlag
1. Manual Trigger: Demo manuell starten.
2. Edit Fields: erfundene Bewerbungs-Mail als Text übergeben.
3. OpenAI Chat Model mit Basic LLM Chain: nur nötige Angaben und einen neutralen Antwortentwurf erzeugen; fehlende Werte markieren.
4. Edit Fields: Datensatz und Antwort klar getrennt ausgeben.
5. Team prüft die Ausgabe manuell. Für die Demo weder einen Airtable-Eintrag anlegen noch eine E-Mail verschicken.

### 4. Geschätzter Zeitgewinn pro Woche
Bei 15 Bewerbungen, heute im Mittel 10 Minuten je Bewerbung und angenommenen 2 Minuten zur Prüfung: **15 × (10 − 2) = 120 Minuten pro Woche**. Das ist eine Beispielrechnung, keine gemessene Einsparung. Einrichtungsaufwand ist nicht enthalten.

### 5. Nächster sinnvoller Schritt
Mit mehreren erfundenen E-Mails prüfen, ob fehlende Angaben als fehlend markiert werden und Entwürfe korrekt sind. Erst danach eine getrennte Testumgebung für einen freigegebenen Postfach- oder Airtable-Anschluss prüfen.
