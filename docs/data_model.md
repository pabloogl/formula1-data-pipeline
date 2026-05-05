# Data Model

This document describes the initial analytical model for version 1 of the Formula 1 Analytics Engineering Pipeline.

## Initial Tables

### `races`

Stores race-level information such as season, round, race name, circuit and date.

### `drivers`

Stores driver attributes such as driver identifier, name, abbreviation and nationality.

### `constructors`

Stores constructor or team attributes.

### `race_results`

Stores race result facts by race, driver and constructor. This table will contain analytical measures such as finishing position, grid position, points and laps.

## Analytical Questions

- Which drivers have the most wins?
- Which constructors score the most points by season?
- How do driver points evolve across seasons?
- Which circuits appear most frequently in the calendar?
- Which drivers gain or lose the most positions from grid to finish?
