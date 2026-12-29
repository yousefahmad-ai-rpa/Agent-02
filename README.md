# Agentic 2x0 — Two Minds, One Voice

**42 Amman | Discovery Piscine — AI**

An AI-assisted communications pipeline that combines the precise structure of an HR recruiter with the engaging, fact-based voice of a technology journalist, then generates bilingual job postings using Python and the Groq API.

## Overview

The project builds on Agentic 0x0 (journalist persona) and Agentic 1x0 (structured HR output). It brings both together by defining a clear instruction hierarchy, using an actual writing sample as a style reference, applying the same prompt template to three distinct job briefs, and localizing the results into Modern Standard Arabic.

## Architecture

```mermaid
flowchart TD
    A[HR structure and hierarchy] --> C[Combined system prompt]
    B[Journalist persona and style example] --> C
    D[jobs.txt] --> E[User prompt template]
    C --> F[Groq API - English]
    E --> F
    F --> G[English postings]
    G --> H[Arabic localization prompt]
    D --> H
    H --> I[Groq API - Arabic]
    I --> J[Arabic postings]
    G --> K[Bilingual HTML dashboard]
    J --> K
```

## Exercises

| Exercise | Objective | Outcome |
|---|---|---|
| [EX00](ex00/) | Persona combination | HR-only, journalist-only and combined prompt examples |
| [EX01](ex01/) | Instruction hierarchy | Resolve a five-line versus six-element conflict |
| [EX02](ex02/) | Style reference and API integration | One English job posting |
| [EX03](ex03/) | Batch generation and localization | Three English and three Arabic postings |

## Preview the Dashboard

- [EX02 — One posting](ex02/index.html)
- [EX03 — Six bilingual postings](ex03/index.html)

The included pages contain **explicitly labeled offline examples**, so they can be opened without credentials; successful script execution replaces the examples with actual API results.

## Technologies

Python 3 standard library, Groq Chat Completions API, prompt engineering, HTML5 and CSS3. No additional Python packages are required.

## Project Structure

```text
agent2/
├── .env.example
├── .gitignore
├── README.md
├── STUDY_GUIDE_AR.md
├── ex00/
│   ├── SKILLS.md
│   └── README.md
├── ex01/
│   ├── SKILLS.md
│   └── README.md
├── ex02/
│   ├── posting.py
│   ├── jobs.txt
│   ├── style.css
│   ├── index.html
│   ├── SKILLS.md
│   └── README.md
└── ex03/
    ├── posting.py
    ├── jobs.txt
    ├── style.css
    ├── index.html
    ├── SKILLS.md
    └── README.md
```

## Getting Started (Windows PowerShell)

Open a terminal in the agent2 directory. If you have not configured your key:

```powershell
Copy-Item .env.example .env
notepad .env
```

Replace the placeholder with your real Groq API key from [Groq Console](https://console.groq.com/keys). Never upload the actual .env to GitHub.

Generate EX02 and return to the project root:

```powershell
Push-Location ex02
python posting.py
Pop-Location
```

Generate both languages in EX03:

```powershell
Push-Location ex03
python posting.py
Pop-Location
```

Open the pages:

```powershell
start ex02/index.html
start ex03/index.html
```

On Linux/macOS, run `python3 posting.py` inside each exercise and open the generated HTML in a browser.

## Implementation Notes

EX02 preserves the supplied Python code outside its three prompt variables. EX03 adds the Arabic system prompt, a second generation loop, HTML escaping, a separate bilingual page section, and RTL styling while retaining the provided API model and original design. The original job briefs remain unchanged. The prior Agentic 0x0 Lina Haddad persona and headline example were recovered from the previous project's SKILLS file; the selected HR field format comes from Agentic 1x0.

SKILLS.md files accumulate decisions and, for convenient study, the prompts and illustrative outputs also appear in them and the exercise README files. Keep the previous two projects' skills files separately.

## Verification and Limitations

The included Python scripts were tested with simulated Groq responses to verify the one-request and six-request workflows, output generation, and Arabic section. The offline previews and browser test examples are illustrative, not records of actual API or independent browser executions. Run the browser exercises and live API scripts with your own account before peer evaluation. Prompt instructions improve consistency but do not guarantee correct formatting, translation, or ATS compatibility. EX02 retains the supplied direct text-to-HTML renderer; EX03 escapes model output. This is an educational workflow, not a validated production recruitment tool. HTML card counts and RTL attributes were checked programmatically; a visual browser check could not be completed in this environment.

## Key Takeaways

- Multiple roles can be composed into a single instruction set.
- An explicit hierarchy resolves conflicting constraints.
- A concrete style sample helps communicate an editorial voice.
- Reusable prompts support consistent batch generation and localization.

---

**42 Amman — Discovery Piscine | Agentic 2x0**
