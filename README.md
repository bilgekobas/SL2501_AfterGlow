# AfterGlow
## Carryover effects in melatonin suppression during repeated evening light exposure in healthy adults

Authors: **Bilge Kobas, Letizia Wörrlein, Siobhan Rockcastle, and Manuel Spitschan**


## Overview

This repository contains study documentation, questionnaire materials, raw measurement files, and processed derivative datasets for the **AfterGlow** study. AfterGlow is a within-subject, controlled chronobiology study investigating how repeated evening light exposure affects melatonin suppression and whether responses carry over across subsequent evenings.

The study examines physiological, behavioural, and subjective responses to dim and bright evening light exposure, with repeated laboratory sessions embedded between ambulatory monitoring periods. The broader aim is to support reproducible analyses of non-visual light effects, including inter-individual variability and potential links between light exposure, circadian physiology, thermoregulation, sleepiness, vigilance, and glucose metabolism.

## Study design

AfterGlow uses a repeated-measures laboratory design in healthy adults. Participants complete multiple evening laboratory sessions under different light-exposure conditions. Each participant acts as their own control.

Core design elements include:

- repeated evening laboratory sessions;
- dim-light and bright-light exposure conditions;
- counterbalanced light-exposure sequences;
- pre- and post-laboratory ambulatory monitoring periods;
- repeated saliva sampling for melatonin assessment;
- continuous core body temperature and skin temperature measurement;
- continuous glucose monitoring;
- repeated subjective questionnaires;
- repeated psychomotor vigilance testing.

The registered scientific title is:

> Carryover effects in melatonin suppression during repeated light exposure in healthy adults: a within-subject controlled trial

Registry: **ISRCTN38107747**  
Acronym: **AFTERGLOW**

## Research questions

The study is structured around the following scientific questions:

1. Does bright evening light exposure produce stronger melatonin suppression than dim evening light?
2. Is melatonin suppression modulated by prior light history?
3. How large is inter-individual variability in melatonin suppression?
4. Does evening light exposure affect subjective sleepiness, vigilance, thermoregulation, or glucose metabolism?
5. Do distal and proximal skin temperature trajectories differ between light-exposure conditions?

## Repository structure

```text
.
├── README.md
├── data/
│   ├── raw.csv
│   ├── raw/
│   │   ├── P01/ ... P10/
│   │   │   ├── continuous/
│   │   │   │   ├── actigraph/
│   │   │   │   ├── actlumus/
│   │   │   │   └── glucose/
│   │   │   └── ##_expsession/
│   │   │       ├── cbt/
│   │   │       ├── ibuttons/
│   │   │       └── pvt/
│   │   └── group/
│   │       ├── daily_logs/
│   │       ├── insession_surveys/
│   │       ├── melatonin/
│   │       ├── metadata/
│   │       ├── screening/
│   │       └── sleep_questionnaires/
│   └── derivatives/
│       ├── 01_glucose_cleaned_20250911T105200.xlsx
│       ├── 01_ibuttons_cleaned_20250923T142900.xlsx
│       ├── 01_insessionsurvey_cleaned_20250901T174900.xlsx
│       └── 01_light_scenario_20250910T133400.xlsx
├── ethics/
│   ├── ethics approval and protocol documents
│   ├── informed consent documents
│   └── participant-facing recruitment materials
└── materials/
    └── questionnaires/
        ├── daily log
        ├── in-session survey
        ├── screening questionnaire
        └── sleep diary
```

## Data contents

### Raw data

The `data/raw/` folder contains participant-level and group-level raw study files.

Participant folders are organized by anonymized participant identifier, for example `P01`, `P02`, and so on. Each participant folder contains continuous monitoring data and repeated experimental-session data.

Typical participant-level contents include:

- `continuous/actigraph/`: ambulatory activity and sleep monitoring files;
- `continuous/actlumus/`: ambulatory light-exposure monitoring files;
- `continuous/glucose/`: continuous glucose monitoring files;
- `##_expsession/cbt/`: core body temperature files;
- `##_expsession/ibuttons/`: distal and proximal skin temperature files;
- `##_expsession/pvt/`: psychomotor vigilance task output files.

The `data/raw/group/` folder contains group-level study records, including daily logs, in-session surveys, melatonin files, session metadata, screening records, and sleep questionnaires.

The file `data/raw.csv` provides a compact inventory of participant sessions, modalities, file counts, and update dates.

### Derivative datasets

The `data/derivatives/` folder contains cleaned datasets prepared for analysis:

| File | Description |
|---|---|
| `01_glucose_cleaned_20250911T105200.xlsx` | Cleaned continuous glucose records with participant, device, timestamp, and glucose columns. |
| `01_ibuttons_cleaned_20250923T142900.xlsx` | Cleaned distal and proximal skin temperature data, including ankle, neck, and distal-proximal gradient columns. |
| `01_insessionsurvey_cleaned_20250901T174900.xlsx` | Cleaned repeated in-session questionnaire responses, including sleepiness, visual comfort, and symptom variables. |
| `01_light_scenario_20250910T133400.xlsx` | Time-resolved light-scenario annotation file by group, evening, and timestamp. |

## Key variables and measurement domains

The repository includes data and documentation for the following measurement domains:

- **Light exposure:** laboratory light scenarios and ambulatory light monitoring.
- **Melatonin:** repeated saliva sampling during evening laboratory sessions.
- **Core body temperature:** ingestible temperature sensor records.
- **Skin temperature:** iButton measurements at distal and proximal body sites.
- **Glucose metabolism:** continuous glucose monitoring before, during, and after the laboratory period.
- **Sleep and activity:** ambulatory monitoring and sleep questionnaires.
- **Subjective state:** repeated in-session ratings, including sleepiness and visual comfort.
- **Cognitive performance:** repeated psychomotor vigilance testing.
- **Session metadata:** timing, protocol adherence, food intake, water intake, bathroom breaks, menstrual-cycle information where applicable, and session notes.

## Ethics and participant documentation

The `ethics/` folder contains protocol versions, participant information, consent documents, ethics correspondence, and the final ethics approval document. The repository currently includes documents dated between March and May 2025, including the approval document dated **2025-05-07**.

Ethics reference in the trial registration: **2025-164-S-SB**, Ethics Committee at the Technical University of Munich.

## Prior conference contribution

A first conference contribution from this project was written by **Letizia Wörrlein** and presented at the **13th Symposium “Licht und Gesundheit”**, held in Dortmund on **25–26 February 2026**.
> Wörrlein, L., Kobas, B., Rockcastle, S., & Spitschan, M. (2026). *Übertragungseffekte bei der lichtinduzierten Melatoninunterdrückung*. In *13. Symposium “Licht und Gesundheit”, 25. bis 26. Februar 2026 in Dortmund*. Bundesanstalt für Arbeitsschutz und Arbeitsmedizin. https://doi.org/10.21934/baua:bericht20260128

## How to use this repository

1. Start with `data/raw.csv` to inspect the available participant sessions and the number of files per session.
2. Use `data/raw/group/metadata/` to link participant, date, session, scenario, timing, and protocol-adherence information.
3. Use `data/derivatives/` for cleaned analysis-ready files where available.
4. Use `ethics/` and `materials/questionnaires/` to reconstruct the study protocol, participant information, and questionnaire instruments.
5. Use raw participant folders when reproducing cleaning pipelines or deriving additional variables from original device outputs.

## Reproducibility notes

At the time of this README, the repository contains data, ethics documents, and questionnaire materials. Analysis scripts are not currently included in the visible top-level repository structure. If analysis code is added later, it should be placed in a dedicated `code/` or `scripts/` folder and linked here with the required software environment and execution order.

Recommended additions for a fully reproducible release:

- cleaning scripts for each measurement stream;
- analysis scripts for primary and secondary outcomes;
- a data dictionary for raw and derivative files;
- a computational environment file, for example `requirements.txt`, `environment.yml`, or `renv.lock`;
- a formal license file;
- a citation file, for example `CITATION.cff`;
- a changelog documenting dataset versions.

## Data protection and responsible use

The dataset contains human-subject research data and should be handled according to the approved ethics protocol, institutional data-protection requirements, and applicable data-sharing agreements. Before public release, confirm that all files have been checked for direct identifiers and sensitive free-text content.

Particular attention should be paid to:

- screening records;
- consent-related documents;
- free-text questionnaire fields;
- session notes;
- device metadata;
- timestamps that could make participants indirectly identifiable.

## Citation

For reuse of the repository, cite the corresponding paper or preprint when available. Until then, cite the repository and the prior conference contribution.

Suggested repository citation:

> Kobas, B., Wörrlein, L., Rockcastle, S., & Spitschan, M. (2026). *AfterGlow: Carryover effects in melatonin suppression during repeated evening light exposure in healthy adults* [Data and study materials]. GitHub repository: `SL2501_AfterGlow`.

## License

No formal license file was identified in the repository at the time this README was prepared. Add a `LICENSE` file before public release to clarify reuse conditions for data, code, questionnaires, and documentation.

## Contact

For questions about the study, data structure, or reuse permissions, contact the project team via the corresponding author of the associated study record or repository maintainer.

---

README prepared for repository organization and public-facing documentation. Last updated: 2026-06-10.
