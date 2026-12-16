# Hallo, ich bin Nils 👋

**AI Automation & Prozessautomatisierung** · n8n · Make · Zapier · KI-Agenten

Ich übersetze Fachprozesse in KI-Agenten und Automationen – vom Prototyp bis zum laufenden Betrieb, mit Monitoring und messbarer Zeitersparnis. Die Abläufe, die ich automatisiere, kenne ich aus über 8 Jahren Praxis in Finanzsachbearbeitung, Fördermittelverwaltung und Projektcontrolling.

📍 Marburg · offen für hybride Rollen im Rhein-Main-Gebiet und Remote
🔗 [LinkedIn](https://linkedin.com/in/andersnils)

---

## 🛠️ Womit ich arbeite

| Bereich | Tools |
|---|---|
| Automatisierung | n8n, Make, Zapier, REST-APIs, Webhooks, JSON, Telegram- und Slack-Bots |
| Künstliche Intelligenz | Claude, Gemini, KI-Agenten, Tool Use, MCP, Prompt Engineering |
| Entwicklung | Claude Code, Google Apps Script, Python (Grundlagen), Google Sheets als Datenbank |
| Arbeitsweise | Human-in-the-Loop, Fehler-Monitoring, Datenschutz von Anfang an |

---

## 🚀 Projekte

### Pantheon – Unternehmensplattform für KMU mit KI-Agenten

Web-Plattform für alle Abteilungen (Vertrieb, Marketing, Finanzen, Personal, Logistik). Prozesse werden per Klick angestoßen, im Hintergrund laufen 6 aktive n8n-Workflows. Kritische Schritte gibt ein Mensch per Telegram frei.

```mermaid
flowchart LR
    A[Eingang<br/>E-Mail · Klick · Telegram] --> B[KI-Agent<br/>versteht & ordnet zu]
    B --> C{Freigabe<br/>durch Mitarbeitende}
    C -->|ok| D[Aktion<br/>Antwort · Mahnung · Lead]
    C -->|ändern| B
    D --> E[Monitoring &<br/>Wochenbericht]
```

| Agent | Was er tut | Ergebnis |
|---|---|---|
| E-Mail-Sortierung | ordnet E-Mails der richtigen Abteilung zu, schreibt Antwortentwürfe, erkennt Eingangsrechnungen | Stunden → wenige Minuten |
| Rechnungsanfragen | findet die Rechnung zum Kunden und verschickt sie als PDF | 30 → ca. 2 Minuten pro Anfrage |
| Mahnwesen | überwacht Zahlungsfristen, 3-stufiges Mahnsystem | Stunden → wenige Minuten |
| Lead-Generierung | sucht auf Zuruf passende Unternehmen in einer Region (z. B. Apotheken in Frankfurt oder Marburg) und legt sie im Akquise-Pool an | Recherche in Sekunden |
| Abfrage-Assistent | beantwortet Fragen zu Vertrieb, Marketing, Finanzen und Service per Telegram – nur aus freigegebenen Bereichen | Antwort ohne Suchen im System |
| Social Media | erstellt Bild- und Textentwürfe für Kampagnen | Planung in Minuten statt Stunden |
| Wochenbericht & Fehler-Monitoring | fasst Leads und Fälle zusammen, meldet Störungen sofort per Telegram | Störungen fallen in Minuten auf |

*Entwickelt in 6 Wochen · Google Apps Script, Google Sheets, n8n, Gemini, Telegram · live vorführbar*

---

### Voice-Agent für die Patientenaufnahme einer Physiotherapie

Nimmt neue Patientinnen und Patienten telefonisch in maximal einer Minute auf (Name, Geburtsdatum, Versicherungsart) und prüft automatisch, ob die Person bereits registriert ist.

```mermaid
flowchart LR
    A[Anruf] --> B[Voice-Agent<br/>fragt Daten ab]
    B --> C{Bereits<br/>registriert?}
    C -->|nein| D[Neuanlage]
    C -->|ja| E[Hinweis an Praxis]
```

*Teamprojekt · Demo · Make*

---

### Jobsuche-Agent

Durchsucht zweimal täglich die Jobbörsen-API der Bundesagentur für Arbeit. Ein KI-Agent bewertet die Angebote per Scoring und schickt nur passende Treffer.

*n8n · REST-API · JSON*

---

### KI-Radar – Wissensmanagement zu neuen KI-Entwicklungen

Neue KI-Entwicklungen erscheinen täglich – das Wissen daraus geht schnell verloren. Der KI-Radar hält es fest und macht es teilbar.

```mermaid
flowchart LR
    A[Link teilen<br/>per Telegram] --> B[Input-Agent<br/>fasst zusammen]
    B --> C[Wissensdatenbank]
    C --> D[Wochenbericht<br/>freitags oder per /bericht]
```

| Agent | Was er tut |
|---|---|
| Input-Agent | fasst geteilte KI-News sofort zusammen und legt sie strukturiert ab |
| Wochenbericht | erstellt jeden Freitag automatisch eine Zusammenfassung als gestaltetes PDF, auf Abruf jederzeit per `/bericht` |

*n8n · Telegram · Google Sheets · in Erweiterung: Zusammenfassung von YouTube-Videos*

---

### KI-Assistenten

11 eigene Assistenten als Gemini Gems und Claude Skills – u. a. für Prüfungsvorbereitung, Onboarding neuer Kursteilnehmender, Prompt-Entwicklung und den Aufbau von Wissensdatenbanken.

---

## 📬 Mehr sehen?

Die Projekte führe ich gern live vor – inklusive der Workflows dahinter. Schreib mir über [LinkedIn](https://linkedin.com/in/andersnils).
