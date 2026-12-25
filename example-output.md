# Beispiel-Output (Process Accelerator)

**Input:**
Eingehende Bewerbungen kommen per E-Mail. Wir lesen sie manuell, kopieren die wichtigsten Infos in Airtable und schicken eine erste Antwort. Das dauert pro Bewerbung 8–12 Minuten.

**Output:**

**1. Die 3 größten Zeitfresser**
- Manuelles Lesen und Bewerten jeder E-Mail
- Kopieren von Daten aus E-Mail nach Airtable
- Individuelles Schreiben der ersten Antwort

**2. Schnellster wirksamer Automatisierungsschritt**
Automatische Extraktion der Kerninfos aus der Bewerbungs-E-Mail und Anlegen eines Airtable-Eintrags + standardisierte erste Antwort.

**3. Konkreter n8n-Workflow-Vorschlag**
1. Gmail Trigger (neue E-Mail im Bewerbungs-Ordner)
2. AI Agent: Extrahiere Name, Position, Erfahrung, Kontaktdaten
3. Airtable Node: Erstelle neuen Record
4. Gmail Node: Sende standardisierte Eingangsbestätigung
5. (Optional) Slack/Teams Benachrichtigung an das Team

**4. Geschätzter Zeitgewinn**
Ca. 6–9 Minuten pro Bewerbung. Bei 20 Bewerbungen/Woche = 2–3 Stunden.

**5. Nächster Schritt**
Automatische Qualifizierungs-Score auf Basis der extrahierten Daten und Routing an die richtige Person.
