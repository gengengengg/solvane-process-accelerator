# Workflow in n8n nachbauen

1. **Manual Trigger** anlegen. Er startet den Test manuell.
2. **Edit Fields (Set)** dahinter anschließen. Unter Manual Mapping ein String-Feld namens `prozess` anlegen und den fiktiven Testfall aus [example-output.md](example-output.md) einsetzen.
3. **AI Agent** anschließen. Bei Source for Prompt **Define below** auswählen und den User Prompt als Expression auf `{{ $json.prozess }}` setzen. Unter Options → System Message den [Recruiting-System-Prompt](system-prompt-recruiting.txt) einsetzen.
4. Am Anschluss **Chat Model** einen **OpenAI Chat Model**-Knoten anschließen und z. B. `gpt-4o-mini` auswählen, falls verfügbar. Eigene API-Zugangsdaten ausschließlich in n8n hinterlegen. Am Anschluss **Tool** den **Calculator** anschließen; er wird nur bei Bedarf benutzt.
5. Mit **Execute workflow** starten. Unter **AI Agent → Output** die fünf Überschriften, konkrete n8n-Schritte, den manuellen Freigabepunkt und die Annahmen der Zeitschätzung prüfen. Vor einem neuen Lauf ggf. angepinnte Agent-Ausgaben lösen, damit kein altes Ergebnis wiederverwendet wird.

Dieser Workflow analysiert eine Beschreibung. Er besitzt keine Gmail- oder Airtable-Verbindung und verschickt keine Nachrichten. Diese Anleitung ist kein n8n-JSON-Export.
