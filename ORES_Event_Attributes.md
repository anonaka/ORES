# ORES Event Attributes v0.1

> Common attributes shared by all ORES events.

| Attribute | Type | Required | Description |
|---|---|:---:|---|
| event_id | string | ✓ | Event identifier (e.g. `ATT.CARRY`). |
| timestamp | number | ✓ | Seconds elapsed from match start. |
| team_id | string | ✓ | Team responsible for the event. |
| player_id | string |  | Primary player associated with the event. |
| x | number |  | Field X coordinate (metres or normalized). |
| y | number |  | Field Y coordinate (metres or normalized). |
| outcome | string |  | Event result (e.g. WON, LOST, SUCCESS, FAILED). |
| metadata | object |  | Event-specific attributes. |

## Event-specific metadata

### PASS.PASS

| Attribute | Type | Description |
|---|---|---|
| receiver_id | string | Intended receiver. |
| distance | number | Pass distance. |

### DEF.TACKLE

| Attribute | Type | Description |
|---|---|---|
| ball_carrier_id | string | Tackled player. |
| dominant | boolean | Whether the tackle was dominant. |

### PEN.CONCEDED / FK.CONCEDED

| Attribute | Type | Description |
|---|---|---|
| reason | string | Infringement reason (e.g. OFFSIDE, HIGH_TACKLE). |

### SCORE.*

| Attribute | Type | Description |
|---|---|---|
| points | integer | Points awarded. |

## Design Principles

- Every event has one `event_id`.
- Event-specific data belongs in `metadata`.
- Avoid creating new event types when a metadata field is sufficient.
- Keep the core event model compact and extensible.
