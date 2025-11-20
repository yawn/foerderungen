# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository is dedicated to researching and classifying funding programs (Förderprogramme) in Germany and the EU. The primary output is a structured database (`foerderprogramme.tsv`) containing detailed information about funding opportunities.

## Core Architecture

### Claude Code Skills

The repository uses a custom Claude Code skill called **`foerderung-recherche`** located in `.claude/skills/foerderung-recherche/`. This skill is automatically activated when users ask about German or EU funding programs.

**What the skill does:**
- Researches funding programs via web search
- Extracts and classifies information according to 15 standardized criteria
- Automatically writes results to `foerderprogramme.tsv` in tab-separated format

**The 15 classification criteria are:**
1. Region (Bundesweit, specific Bundesland, or EU)
2. Anbieter (provider organization, e.g., KfW, SAB, BAFA)
3. Programm (program name, text only)
4. URL (complete URL to official program page)
5. Ziel (target audience and goals)
6. Ausschluss (exclusion criteria)
7. Exklusiv (whether it's combinable with other funding)
8. Publikum (Individuum, Firma, Beide, Organisation)
9. Typ (Zuschuss, Kredit, Wagniskapital, Matching Funds, Stipendium, Bürgschaft)
10. Zinssatz (interest rate if applicable)
11. Laufzeit (duration in months)
12. Fördersumme/Monat (monthly funding amount)
13. Fördersumme (total funding amount)
14. Startzeitpunkt (when applications can be submitted)
15. Status (Aktiv, Pausiert, Beendet, Geplant, or `-` if unknown)

### Data File: `foerderprogramme.tsv`

**Critical file handling rules:**
- **Format:** Tab-separated values (TSV), UTF-8 encoded
- **Location:** `/Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv`
- **Write mode:** APPEND ONLY - never overwrite existing data
- **Header:** Written only once when file is created or empty
- **Concurrency:** See parallel execution section below

**File safety for parallel instances:**
When multiple Claude Code instances run simultaneously, data integrity MUST be preserved:
1. Read the entire file first before writing
2. Check for duplicates (via program URL)
3. Append new line to existing content
4. Write the complete file in ONE operation (or use `flock` for atomic writes)
5. For bulk processing, ALWAYS use the `parallel-foerderung-orchestrator` agent

### Parallel Execution Agent

The repository includes a specialized agent (`parallel-foerderung-orchestrator`) in `.claude/agents/` for processing multiple funding queries concurrently while maintaining thread-safe file access.

**When to use this agent:**
- User provides multiple funding programs to research (>3 programs)
- Bulk processing of funding search terms
- Any scenario where the `foerderung-recherche` skill needs to run in parallel

**Critical requirements:**
- Implement strict mutex/lock patterns to prevent concurrent writes to `foerderprogramme.tsv`
- Either collect all results in memory and write sequentially, or use a queue-based approach
- NEVER allow simultaneous writes that could corrupt the file
- Use batches of 5-10 concurrent tasks for optimal performance
- Track success/failure rates and provide summary reports

## File Structure

```
.
├── foerderprogramme.tsv                    # Main data file (TSV format)
├── .claude/
│   ├── skills/
│   │   └── foerderung-recherche/
│   │       ├── SKILL.md                   # Main skill definition
│   │       └── klassifizierung-template.md # Reference documentation
│   └── agents/
│       └── parallel-foerderung-orchestrator.md # Parallel execution agent
└── CLAUDE.md                              # This file
```

## Common Workflows

### Single Funding Program Research

When a user mentions a funding program name or asks about a specific program:
1. The `foerderung-recherche` skill activates automatically
2. Research the program via WebSearch and WebFetch
3. Extract all 15 criteria
4. Output tab-separated line
5. Append to `foerderprogramme.tsv`
6. Confirm to user with file path and total entry count

### Bulk Funding Research

When a user provides multiple programs or a list:
1. Use the `parallel-foerderung-orchestrator` agent (NOT direct parallel skill calls)
2. The orchestrator handles file locking and coordination
3. Results are written safely without conflicts

### General Funding Search

When a user asks "what funding programs exist for X?":
1. Search for relevant programs
2. List 5-10 options
3. Ask which ones to classify in detail
4. Process selected programs

## Data Integrity Rules

1. **Never overwrite** `foerderprogramme.tsv` - always append
2. **Never guess** classification values - use `-` for unknown fields
3. **Always use TAB characters** (`\t`) as separators, never spaces
4. **Separate URL field** - program name and URL must be in separate columns
5. **No line breaks** within TSV fields
6. **UTF-8 encoding** for proper German character support
7. **Check program status** on official page - mark as Aktiv, Pausiert, Beendet, or Geplant

## Research Sources Priority

**Bundesweit (Federal):**
- KfW: https://www.kfw.de
- BAFA: https://www.bafa.de
- EXIST: https://www.exist.de
- Förderdatenbank: https://www.foerderdatenbank.de

**Bundesländer (States):** Each state has its own funding bank (e.g., SAB for Sachsen, NBank for Niedersachsen)

**EU Programs:**
- Horizon Europe
- EFRE (European Regional Development Fund)
- ESF (European Social Fund)
- EIC (European Innovation Council)

Always use official sources from these institutions.
