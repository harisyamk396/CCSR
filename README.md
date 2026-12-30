# CCSR — Cybercrime Crime Scene Reconstructor

A local, browser-based educational digital-forensics prototype. It reconstructs a possible incident timeline from supplied records, visualizes relationships between entities, manages evidence metadata, runs transparent rule-based analysis, and exports reports.

## Run the project

**No installation or Python environment is required.**

1. Extract `CCSR_Cybercrime_Crime_Scene_Reconstructor.zip`.
2. Open the extracted folder.
3. Double-click `index.html` (or open it in Chrome, Edge or Firefox).
4. The demo case loads automatically.

For a local web server (optional), open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Investigation overview and triage score
- Chronological event timeline with severity filtering
- Relationship map of hosts, users and addresses
- Evidence locker with manual registration and file import
- SHA-256 calculation for files selected for import (Web Crypto API; use localhost/HTTPS if browser restrictions apply)
- Session-local chain-of-custody activity log
- Rule-based attack-sequence hypotheses and recommendations
- HTML report, JSON case export, CSV evidence and event export
- Import JSON case files or CSV/TXT log files

## Supported input formats

### CCSR JSON
Use the included `sample-case.json` as a template. The root object may contain:
- `case`: `id`, `name`, `status`
- `events`: array of event objects
- `evidence`: array of evidence objects

Each event can include `time`, `severity`, `title`, `description`, `source`, `actor`, `src`, `dst`, and `kind`.

### CSV
A CSV file can contain columns such as:
`time,severity,title,description,source,actor,src,dst,kind`

### Plain text
Each non-empty line is imported as an event description. The application assigns an import timestamp and marks the event `low` until reviewed.

## Important limitations

- This is a prototype and educational aid, not a certified forensic suite.
- Demo records are fictional. The external IP addresses in the demo are documentation-only example ranges.
- The analysis engine uses transparent heuristics. It is not a trained AI model and does not establish attribution, intent, compromise or data theft.
- The network scene shows relationships mentioned by records, not independently verified network sessions.
- Browser storage is not used as a permanent evidence vault. The case is held in the current page session; export your work before closing the tab.
- For real investigations, preserve originals, document acquisition methods, record time zones and clock drift, use write blockers where appropriate, and follow your organization's legal and evidence-handling procedures.

## Project structure

- `index.html` — application layout
- `styles.css` — visual design and responsive layout
- `app.js` — data handling, analysis, evidence hashing and exports
- `sample-case.json` — fictional demonstration case

## Suggested future extensions

1. Python/Flask API and SQLite case database
2. Plaso/log2timeline and EVTX ingestion adapters
3. PCAP metadata parsing with Zeek
4. Volatility memory-analysis integration
5. ML-assisted anomaly ranking with explainable feature contributions
6. Multi-user roles, signed audit logs and immutable evidence storage
