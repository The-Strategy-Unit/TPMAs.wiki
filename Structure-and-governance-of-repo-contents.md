Proposed structure and governance ideas for discussion:

## Users
- DS colleagues
- SU analysts

## Common user tasks (which will be added to the 'Examples of TPMA tasks' tab eventually)

- I need my app to draw in the current set of TPMA descriptions
- I need to know which version of a TPMA was used for a particular scenario
- I want to use a novel grouping of TPMAs for bespoke work
- I want to fix a typo in a TPMA description
- I want to add/remove/modify fundamental elements of a TPMA
- I want to know confidently which code corresponds to which text description of a TPMA

## Proposed layout

```mermaid
---
config:
  theme: redux
  layout: dagre
  look: classic
---
flowchart TD
    n1["📁 <b>ROOT</b><br>Repo Owner: CW/SW"]

    n1 --> n2["CODEOWNERS"]

    n1 --> n6["📁 <b>reference</b>"]
    n6 --> n7["tpma-lookup.csv<br>Owner: SW"]

    n1 --> n8["📁 <b>groupings</b>"]
    n8 --> n9["grouping_lookup_1.csv<br>Owner: X"]

    n1 --> n10["📁 <b>descriptions</b>"]
    n10 --> n11["AAE_AA_001.md<br>Owner: Y"]

    n1 --> n12["📁 <b>code</b>"]
    n12 --> n13["AAE_AA_001.py<br>Owner: Z"]

    n1@{ shape: rect}
```

## Content of files

### tpma-lookup.csv

This is the main metadata file covering all current and previous TPMAs.
The elements I suggest this file retains are:

- code; e.g. AE-AA-001
- name; e.g. Discharged from A&E with No Investigation or Treatment	
- subtype; e.g. Adult, Ambulance Conveyed
- tpma_variable; e.g. discharged_no_treatment_adult_ambulance
- activity_type; e.g. A&E
- tpma_type; e.g. Activity Avoidance	
- tpma_mechanism; e.g. Redirection/Substitution
- tpma_clinical_group; e.g. Emergency Department and Acute Medicine Activity
- current_flag; Y/N. Used to automate filtering to only most up to date TPMAs list
- replaces; Simply the code of the TPMA that this one replaces.

This would remove the current columns of active from/to, which are currently model versions. 
Tagged commits should allow the version history to be used to understand historical model version: TPMA version links.

### Grouping files

Each type of novel grouping beyond those in the tpma-lookup.csv would be added to this folder as a separate CSV with only 2 columns; 'code' and 'group'. 
This file should be named according to a TBD sensible naming convention.

### Code files

I've not checked with the team if this is feasible/desirable, but ideally we'd keep the 'official' complete version of the code that specifies each TPMA in a separate file in this folder, as a .py named using the TPMA code.
Code would then be read in to wherever needed and would always be the most up to date version.

### Descriptions

These markdown files should live in their own folder within /resources/.  
The are simple markdown, no YAML, no code.
Each file is named using only the TPMA code.
Description files need to be altered when a) small changes e.g. typos need to be fixed, or b) substantial changes are made. 
The latter a deemed 'substantial' if they would require users to revisit the alignment of proposed/planned interventions to the TPMA definition.
In this instance, the TPMA would effectively be replaced with a new one (as determined in the governance document that will be linked here in due course).
In this way, the historical descriptions will be retained and linked with a retired TPMA code, thereby allowing for version control.
The small (e.g. typo) changes in the first example above likely do not need to be tracked in the same way, so versioning the text changes here is sufficient through commits without any other special considerations.

## Ownership

CW to have overall repo ownership, but file-based ownership after that, as described in the diagram above.

Governance over TPMA change decisions is being written up in a separate document.
