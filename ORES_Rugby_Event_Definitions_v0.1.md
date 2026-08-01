# ORES Rugby Event Definitions v0.1

> Draft specification for an open rugby event model.

## 1. POSSESSION

### Definition

A possession begins when a team gains controlled possession of the ball
and ends when control is lost.

### Possession Starts

-   Kick reception
-   Pass reception
-   Lineout won
-   Scrum won
-   Turnover won
-   Interception
-   Loose ball recovery

### Possession Ends

-   Opponent gains possession
-   Knock-on
-   Forward pass
-   Penalty resulting in opponent possession
-   Try
-   End of half / full time

## 2. ATT.CARRY

### Definition

A player advances while maintaining controlled possession of the ball.

### Start

-   Ball is under player control.
-   Player intentionally moves with the ball.

### End

-   Pass
-   Kick
-   Tackle
-   Try
-   Ball lost
-   Ball out of play

### Derived Metrics

-   Carry metres
-   Gain metres
-   Carry duration

## 3. PASS.PASS

### Definition

Intentional transfer of the ball to a teammate.

### Success

Receiver gains controlled possession.

### Failure

-   Forward pass
-   Ball to ground
-   Interception

## 4. PASS.OFFLOAD

### Definition

A pass released during or immediately before a tackle while the ball
carrier remains engaged by defenders.

## 5. KICK.PUNT

Long tactical kick from hand.

## 6. KICK.BOX

Kick executed near a ruck or maul, typically by the scrum-half.

## 7. KICK.GRUBBER

Kick rolled along the ground.

## 8. KICK.CHIP

Short kick played over defenders.

## 9. DEF.TACKLE

### Successful Tackle

The ball carrier is held and brought to ground according to the Laws of
Rugby.

## 10. DEF.MISSED_TACKLE

A defender attempts but fails to stop the ball carrier.

## 11. TURN.JACKAL

A legal turnover won at the tackle area before a ruck forms or according
to the Laws.

## 12. RUCK

### Definition

A ruck is formed when at least one player from each team, on their feet,
are in physical contact over the ball on the ground.

## 13. MAUL

### Definition

A maul consists of the ball carrier and at least one player from each
team, all on their feet and bound together.

## 14. SCRUM

### Outcomes

-   Won
-   Lost
-   Penalty
-   Free Kick

## 15. LINEOUT

### Outcomes

-   Won
-   Lost
-   Steal
-   Not Straight

## 16. SCORE.TRY

Ball is grounded in the opponents' in-goal area according to the Laws.

## Core Metrics

### Possession %

Time in possession divided by total ball-in-play time.

### Carry Metres

Distance advanced during ATT.CARRY.

### Tackle Success %

Successful tackles / tackle attempts.

### Ruck Retention %

Rucks retained / total attacking rucks.

## Minimal JSON Example

``` json
{
  "event":"ATT.CARRY",
  "team":"JPN",
  "player":15,
  "start":513.32,
  "end":515.91,
  "gain_metres":8
}
```
