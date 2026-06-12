# Shared E-Scooter Mobility in Torino

Analysis of shared e-scooter trip data from three operators (Lime, Voi, Bird) in Torino across 2024-2025. Submitted as homework for *Transport Innovation for a Sustainable, Inclusive and Smart Mobility*, Prof. Cristina Pronello, Politecnico di Torino, 2025-2026.

## Data sources

Trip data is operator-provided and not redistributed in this repository. External reference data used:
- ISTAT 94-zone census shapefile (Geoportale Comune di Torino)
- GTT static GTFS feed (aperTO portal)
- Voi Technology AB 2024 audited annual report

## Reproducing

Requires Python 3.11. Install dependencies with `pip install -r requirements.txt`. Run notebooks in order: 01 (cleaning, per operator) through 05 (business model). Each notebook reads from `data/cleaned/` and writes results to `outputs/`.