# Solvane Process Accelerator

Ein n8n-Prototyp, der **manuelle Recruiting-Prozesse analysiert** und einen konkreten ersten Automatisierungsschritt vorschlägt.

## Demo: MFA-Bewerbungen in einer fiktiven Arztpraxis

Eine Praxis erhält Bewerbungen per E-Mail. Die Praxismanagerin überträgt Angaben von Hand und schreibt Eingangsbestätigungen. Der Prototyp analysiert diese Beschreibung und schlägt einen Ablauf vor, der die Eingabe vorbereitet, während das Team die Kontrolle behält.

- [Testfall und Beispielausgabe](example-output.md)
- [Workflow in n8n nachbauen und testen](n8n-workflow-structure.md)
- [Weitere Recruiting-Testfälle](recruiting-examples.md)

**Umgesetzt:** Manuelle Prozesseingabe → KI-Analyse → Vorschlag für n8n. Der Analyzer wurde mit fiktiven Daten in n8n ausgeführt. Die Beispielausgabe hier ist eine redaktionelle Illustration und kein unveränderter Laufmitschnitt.

**Nicht umgesetzt:** E-Mail-Eingang, Airtable-Schreibzugriff und Versand. Der Prototyp bewertet keine Bewerber und trifft keine Personalentscheidungen. Die Zeitersparnis in der Demo ist eine Schätzung, kein gemessener Produktivwert.

Technik: n8n, OpenAI Chat Model und Calculator.
