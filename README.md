# Responsibility Atlas

A browser tool for working out who is responsible when a doctor follows an AI treatment recommendation and a patient is harmed. It structures your own analysis and never gives a verdict.

Built for a group assignment in ENGR4960J (Global Engineering Ethics).

**Live demo:** https://fhilia.github.io/responsibility-atlas/

<!-- Add a screenshot of the responsibility map (step 6) as docs/screenshot.png, then replace this line with: ![Responsibility map](docs/screenshot.png) -->

## What it is

One HTML file. No libraries, no server, no account. Open it in a browser and it works, even offline. Everything you type is saved in your own browser and never sent anywhere.

The program does not decide who is responsible. It shows your own inputs as pictures, counts and questions, so the reasoning stays yours.

## The case

The case is fictional. Meridian General Hospital uses TreatWise, a machine learning system made by MedLogic Systems, to recommend drug plans. It shows a "94% confidence" score. About 90% of its training data came from patients under 65. A 71 year old patient with reduced kidney function was harmed after the doctor, who had about 6 minutes per patient, followed the recommendation. Hospital policy says clinicians keep final authority.

Every fact in the case is editable, so the tool can be used for other cases too.

## What you can do in it

Eight steps, each with a plain language guide:

| Step | What it covers |
| --- | --- |
| 1. Sources | A library of references with notes and tags, plus an evidence tracker that shows which claims have a source ID |
| 2. Define the case | Scenario, harm, facts with evidence, missing information, an interactive timeline and a lifecycle strip |
| 3. Stakeholders and duties | People, organisations and technical components, connections between them, a duty ownership matrix, and sliders for knowledge, authority and control |
| 4. Three models | Causal, organisational and forward looking responsibility, a comparison matrix, and "What if?" prompts |
| 5. Gap investigation | Whether a responsibility gap may exist, where, what causes it, who could own it, and how to fix and check it |
| 6. Responsibility map | An interactive SVG map of stakeholders and links, styled by your own assessments |
| 7. Reflect and conclude | Final answers, an argument builder (claim, evidence, objection, reply), reflection prompts and a completeness checklist |
| 8. Concepts | A glossary of nine concepts linked to the readings |

Also included:

1. **Duty ownership matrix.** Mark each duty as Owns, Shares, Informed or Nobody. Duties nobody owns raise an alarm band and glow amber.
2. **Four assessment statuses.** Supported, Contested, Not established and Unassessed. Each uses a symbol and a shape as well as a colour.
3. **Team mode.** Entries are tagged by member. Export a member file, merge teammates' files, and open a group view that lists where members disagree.
4. **Export.** Save as JSON, plain text, LaTeX with a BibTeX file, a report view, or print to PDF.
5. **Quick jump.** Press Ctrl+K (Cmd+K on Mac) to jump to any step, tool, source or stakeholder.

## How the AI suggestions work

The suggestion panel is not a language model. It is an offline library of questions written in plain JavaScript. Each rule looks at what you entered (for example, a fact with no evidence) and returns a prompt with a "why you see this" line.

1. A guard function blocks any suggestion that says someone "is responsible", "is to blame" or "is at fault".
2. You accept, edit or dismiss each suggestion. Every choice is logged with a time and can be included in the export as an AI use log.
3. To plug in a real model later, replace the body of one function, `fetchSuggestions()`, which is commented in the source. The rest of the pipeline stays the same.

## What it cannot do

1. It cannot verify facts, sources or legal accuracy. You must check every reference yourself.
2. It cannot tell you whether an ethical conclusion is correct.
3. It cannot grade your work. Progress rings and the checklist only count what you filled in.

## Run it

1. Open the live demo link above, or
2. Download `index.html` and double click it.

## Keyboard and accessibility

1. Everything works with Tab, Shift+Tab, Enter and Space.
2. On the map, Tab to a node, press Enter to select it, and use the arrow keys to move it (hold Shift for bigger steps). Escape clears the selection.
3. Animations respect the system "reduce motion" setting.

## How it is built

Plain HTML, CSS and JavaScript in one file, with the fonts (IBM Plex and Manrope) embedded so it works offline. The code is organised in layers:

| Layer | Where to look |
| --- | --- |
| State | `defaultState`, `S`, `commit`, `migrate` |
| Step router | `STEPS`, `go`, `onRoute`, `renderStage` |
| Model library | `MODELS`, `STATUSES`, `GAP_*`, `GLOSSARY` |
| Map renderer | `buildMap`, `geom`, `attachNodeDrag` |
| Suggestion engine | `fetchSuggestions`, `OFFLINE_LIBRARY`, `guardSuggestion` |
| Merge logic | `mergeProjects` |
| Export | `buildReport`, `toText`, `toLatex`, `toBibtex`, `toPrintHTML` |

## Known limitation

The AI suggestions come from a fixed question library, so they can miss stakeholders or situations that nobody wrote a rule for. The most useful next step would be an evidence based assistant that reads the case, the stakeholder links, the user's judgments and the sources, and explains which evidence led to each suggestion. It would still never assign responsibility.

## AI statement

This program was built with AI assistance (vibe coding). The case, hospital, company and patient are fictional.