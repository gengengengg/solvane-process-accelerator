# Solvane Process Accelerator

AI-gestützter Prozess-Auditor, der manuelle Abläufe analysiert und direkt den ersten n8n-Automatisierungsschritt vorschlägt.

**Repo für Bewerbung bei Lippe Personal (Werkstudent KI-Automatisierung)**

## Was es macht
1. Nimmt eine Prozessbeschreibung entgegen
2. Identifiziert die 3 größten Zeitfresser
3. Schlägt den schnellsten wirksamen Automatisierungsschritt vor
4. Gibt einen konkreten n8n-Workflow-Vorschlag aus
5. Schätzt den Zeitgewinn

## Dateien
- `system-prompt.txt` – fertiger System-Prompt für den AI Agent
- `n8n-workflow-structure.md` – genaue Node-Struktur
- `example-output.md` – Beispiel mit Recruiting-Prozess
- `bewerbung-text.md` – fertige Texte für die Bewerbung

## Tech
- n8n
- OpenAI (GPT-4o) oder xAI Grok
- AI Agent Node

## Beispiel-Input
„Eingehende Bewerbungen kommen per E-Mail. Wir lesen sie manuell, kopieren die wichtigsten Infos in Airtable und schicken eine erste Antwort. Das dauert pro Bewerbung 8–12 Minuten.“

## Warum relevant
Direkt auf Recruiting- und Prozess-Automatisierung ausgerichtet. Zeigt unternehmerisches Denken statt nur Tool-Bedienung.
