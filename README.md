# APT29 (Cozy Bear) – Threat Analysis and Selective Emulation

This repository accompanies a formal research study on APT29 (also known as Cozy Bear or NOBELIUM), a nation-state-linked advanced persistent threat known for stealthy, long-term cyber-espionage operations.

The project follows a phased approach:
1. Static analysis of publicly available threat intelligence
2. Documentation of multiple APT29 campaigns
3. Selective and ethical simulation of persistence mechanisms in a controlled virtual environment

## Repository Structure

- `Background/`
  Foundational material covering APT concepts, threat modeling, and analytical context used to support the main report.

- `Campaigns/`
  Summaries of multiple APT29 campaigns and malware families (e.g., HALFRIG, QUARTERRIG, SNOWYAMBER, and other notable operations) to illustrate the evolution of the threat group.

- `Techniques/`
  Analysis of persistence and execution techniques associated with APT29, including justification for selected techniques used in simulation.

- `Simulation/`
  Reserved for controlled, non-destructive simulations demonstrating selected APT29 persistence behaviors using benign payloads.

- `Report/`
  Contains the finalized PDF version of the research report submitted for evaluation.

- `References/`
  Curated collection of public threat intelligence reports, CERT advisories, vendor analyses, and research blogs referenced throughout the study.

- `drafts/`
  Local working directory for report drafts and notes (excluded from version control).

## Scope and Ethics

This project focuses on defensive analysis and safe emulation of selected persistence mechanisms. Techniques involving credential theft, authentication modification, or destructive behavior are analyzed conceptually but not implemented.

## Status

Static research and documentation phase in progress. Simulation artifacts will be added in later stages.
