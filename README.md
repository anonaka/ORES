# ORES

**ORES** stands for **Open Rugby Event Standard**.

ORES is a compact, open event vocabulary for describing rugby matches in a consistent and machine-readable way.

## Scope

ORES v0.1 defines:

- a compact rugby event catalog
- common event attributes
- bilingual English/Japanese terminology
- a minimal JSON representation

ORES does not attempt to reproduce any proprietary commercial data specification.

## Files

- `ORES_Event_Catalog_v0.3.md`  
  Bilingual catalog of core rugby events.

- `ORES_Event_Attributes_v0.1.md`  
  Common and event-specific attributes.

## Minimal Event Example

```json
{
  "event_id": "ATT.CARRY",
  "timestamp": 534.2,
  "team_id": "home",
  "player_id": "15",
  "x": 34.5,
  "y": 18.2,
  "outcome": "SUCCESS",
  "metadata": {}
}
```

## Design Principles

- Keep the vocabulary compact.
- Prefer attributes over unnecessary event proliferation.
- Use stable event identifiers such as `ATT.CARRY`.
- Separate the event type from its result.
- Keep definitions understandable to analysts, developers, and researchers.

## Status

Version: `0.1-draft`

This repository is an early draft and may change as definitions are reviewed.

## License

A license has not yet been selected.
