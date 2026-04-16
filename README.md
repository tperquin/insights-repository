# Insights Repository — Sessy

AI-aangedreven research repository voor kwalitatief gebruikersonderzoek bij Sessy.

## Wat doet deze tool?

Met de Insights Repository kun je:
- **Transcripties opslaan** van interviews, prototype tests en surveys
- **AI-vragen stellen** over alle verzamelde data ("wat zeiden respondenten over onboarding?")
- **Onderbouwde antwoorden** krijgen met bronvermelding per respondent en directe quotes
- **Onderzoeken beheren** met tijdgeest, interviewscripts en context
- **Visuele output** uploaden (Miro-screenshots, PDF's)

## Hoe werkt het?

- **Hosting:** GitHub Pages (deze repository)
- **Data-opslag:** `data.json` in deze repository, gelezen/geschreven via de GitHub API
- **AI:** Anthropic Claude API (claude-sonnet-4-6)
- **Geen database nodig** — GitHub is de database

## Aan de slag

1. Ga naar **https://tperquin.github.io/insights-repository/**
2. Open **Instellingen** in de zijbalk
3. Vul je GitHub token en Anthropic API key in
4. Klaar — je kunt vragen stellen en data toevoegen

## Token aanmaken

Elke gebruiker heeft een eigen GitHub Personal Access Token nodig:

1. Ga naar [github.com/settings/tokens?type=beta](https://github.com/settings/tokens?type=beta)
2. Klik **Generate new token**
3. Naam: `Insights Repository`
4. Repository access: **Only select repositories** > `insights-repository`
5. Permissions > Contents: **Read and write**
6. Kopieer de token en vul deze in bij Instellingen in de tool

## Tech stack

- Pure HTML/CSS/JavaScript (geen framework, geen build-stap)
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js) voor .docx parsing
- [PDF.js](https://mozilla.github.io/pdf.js/) voor PDF-naar-afbeelding
- Sessy huisstijl (Quicksand, Catamaran, brand colors)
