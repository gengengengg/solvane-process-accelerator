# n8n Workflow Structure – Solvane Process Accelerator

## Nodes (in order)

1. **Manual Trigger**
2. **Set** – Field `prozess` (String)
3. **AI Agent**
   - System Prompt: see `system-prompt.txt`
   - Model: OpenAI GPT-4o or xAI Grok (whatever is available)
4. **(Optional) Set** – Format output cleanly

## How to test
Paste this into the `prozess` field:

```
Eingehende Bewerbungen kommen per E-Mail. Wir lesen sie manuell, kopieren die wichtigsten Infos in Airtable und schicken eine erste Antwort. Das dauert pro Bewerbung 8–12 Minuten.
```

## Expected output structure
- 3 größte Zeitfresser
- Schnellster wirksamer Automatisierungsschritt
- Konkreter n8n-Workflow-Vorschlag (4–6 Schritte)
- Geschätzter Zeitgewinn pro Woche
- Nächster sinnvoller Schritt danach
