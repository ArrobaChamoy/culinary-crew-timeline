# Culinary Crew: Open Food Science Timeline & Schema

An open-source interactive timeline and Open Educational Resource (OER) connecting historical culinary milestones directly to underlying biochemical and physical phenomena.

## Project Status
Currently in **Phase 1**: initial architecture, primary-source dataset schema (`/data/events.json`), and automated scientific verification pipeline design.

## Core Architecture
- **Timeline Engine:** Static decoupled UI rendering chronological command tickets ("comandas") and detail cards.
- **Data Ingestion Pipeline:** Structured JSON datasets enforcing primary-source scientific citations.
- **Validation Engine:** Automated schema checking and cross-referencing against primary peer-reviewed literature.

## Data Standard
Every milestone in this repository enforces a mandatory `"ciencia"` field backed by peer-reviewed literature or historical treatises.

## License
Distributed under the MIT License. See `LICENSE` for details.
