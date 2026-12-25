# Recruiting-spezifische Beispiele für den Process Accelerator

## Beispiel 1: Bewerbungseingang per E-Mail
**Input:**
Eingehende Bewerbungen kommen per E-Mail. Wir lesen sie manuell, kopieren die wichtigsten Infos in Airtable und schicken eine erste Antwort. Das dauert pro Bewerbung 8–12 Minuten.

**Erwarteter Fokus:**
Gmail Trigger → AI Agent (Extraktion) → Airtable → Gmail (Bestätigung)

## Beispiel 2: Manuelles Screening
**Input:**
Wir öffnen jede Bewerbung, lesen Lebenslauf und Anschreiben und entscheiden manuell, ob der Kandidat in die engere Auswahl kommt. Das dauert 5–8 Minuten pro Bewerbung.

**Erwarteter Fokus:**
AI Agent mit strukturiertem Output (Score + Begründung) → Airtable Update → Slack/Teams Notification bei Score > X

## Beispiel 3: Follow-up und Status-Updates
**Input:**
Nach dem ersten Gespräch schicken wir manuell Follow-up-Mails und aktualisieren den Status in der Tabelle. Das vergessen wir oft oder es dauert lange.

**Erwarteter Fokus:**
Airtable Trigger (Status-Change) → AI Agent (personalisiertes Follow-up) → Gmail

## Beispiel 4: Wöchentliches Reporting
**Input:**
Jeden Freitag zählen wir manuell offene Stellen, Bewerbungen und Interview-Status zusammen und schreiben eine Mail an den Geschäftsführer.

**Erwarteter Fokus:**
Schedule Trigger → Airtable → AI Agent (Zusammenfassung) → Gmail / Slack
