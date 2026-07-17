# Happiffy

Happiffy builds privacy-aware digital wellbeing experiences that help people reflect, connect, and access appropriate support.

## Happify Platform

| Repository | Purpose |
| --- | --- |
| Happify-FE | React web application for wellbeing dashboards, anonymous community, and care workflows. |
| Happify-BE | Node.js API, PostgreSQL data layer, Firebase integration, community safety, and professional-care workflows. |
| Happify-AI | FastAPI service for voice processing, journal reflection, supportive responses, and safety-oriented analysis. |
| Happify-Mobile | Flutter application for mood tracking, journaling, companion devices, and care access. |

## What We Build

- Mood tracking, journaling, and mindfulness experiences
- Supportive AI companion interactions with clear safety boundaries
- Anonymous community participation and moderation tools
- Professional referral and care-chat workflows
- Privacy-preserving aggregated wellbeing insights
- Companion-device integration for opt-in wellbeing support

## Principles

- **Privacy by design** — Public community content is anonymous, and aggregated maps do not expose individual locations.
- **Safety first** — AI is supportive, not diagnostic, and higher-risk situations use explicit safety pathways.
- **Human support matters** — The platform connects users to professional-care options when appropriate.
- **Accessible by default** — Interfaces support responsive layouts and user-controlled accessibility preferences.
- **Secure operations** — Credentials, service tokens, Firebase files, and signing keys are never committed to repositories.

## Architecture

```text
Happify Web and Mobile Clients
              |
              v
       Happify Backend API
       |        |        |
       v        v        v
PostgreSQL   Firebase   Happify AI
              |
              v
       Optional Companion Devices
```

## Contributing

Each repository is independently versioned and deployed. Before opening a change, review the repository README, keep secrets out of source control, and run the documented quality checks.

## Team Members
- Andrian Pratama: Full Stack Developer
- Khalisa Amanda Sifa Ghaizani: IoT Engineer
- Michella Arlene Wijaya Radika: Product Developer
- Stanley Nathanael Wijaya: Product Developer

<b>Happify: Detect, Support, Grow Together!</b>
