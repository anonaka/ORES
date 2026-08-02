# ORES Event Catalog v0.3

> Compact bilingual rugby event catalog.  
> This version prioritizes consistency and removes redundant event types.

## Attack

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `ATT.CARRY` | Carry | キャリー | Ball carrier advances while maintaining control. |
| `ATT.PICK_AND_GO` | Pick and Go | ピック＆ゴー | Player picks the ball from the base of a ruck or maul and immediately carries. |
| `ATT.LINE_BREAK` | Line Break | ラインブレイク | Ball carrier breaks through the defensive line. |
| `ATT.DEFENDER_BEATEN` | Defender Beaten | ディフェンダービート | Ball carrier evades or breaks an attempted tackle. |

## Passing

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `PASS.PASS` | Pass | パス | Ball is intentionally transferred to a teammate. |
| `PASS.RECEPTION` | Reception | パスレシーブ | Player gains controlled possession from a pass. |
| `PASS.OFFLOAD` | Offload | オフロード | Pass is made while the ball carrier is being tackled or immediately before going to ground. |
| `PASS.FORWARD` | Forward Pass | スローフォワード | Pass travels forward from the passer's hands. |
| `PASS.KNOCK_ON` | Knock-on | ノックオン | Player loses the ball forward during a passing or receiving sequence. |

## Kicking

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `KICK.PUNT` | Punt | パントキック | Ball is dropped and kicked before touching the ground. |
| `KICK.BOX` | Box Kick | ボックスキック | High tactical kick, usually from behind a ruck or maul. |
| `KICK.GRUBBER` | Grubber | グラバーキック | Low kick intended to roll or bounce along the ground. |
| `KICK.CHIP` | Chip Kick | チップキック | Short kick played over or through the defensive line. |
| `KICK.BOMB` | Bomb | ハイパント | High contestable kick intended to allow teammates to challenge for possession. |
| `KICK.CLEARANCE` | Clearance Kick | クリアランスキック | Kick used primarily to move play away from the defending team's territory. |
| `KICK.RESTART` | Restart Kick | リスタートキック | Kick used to restart play after a score or at the start of a period. |
| `KICK.GOAL_ATTEMPT` | Goal Attempt | ゴールキック試行 | Conversion, penalty-goal, or drop-goal attempt. |

## Receiving

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `RECEIVE.KICK` | Kick Reception | キックレシーブ | Player gains control of a kick. |
| `RECEIVE.RESTART` | Restart Reception | リスタートレシーブ | Player gains control of a restart kick. |
| `RECEIVE.LOOSE_BALL` | Loose-ball Recovery | ルーズボール回収 | Player gains control of a loose ball. |

## Defence

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `DEF.TACKLE` | Tackle | タックル | Defender legally brings or holds the ball carrier to ground. |
| `DEF.MISSED_TACKLE` | Missed Tackle | ミスタックル | Defender attempts but fails to complete a tackle. |
| `DEF.DOMINANT_TACKLE` | Dominant Tackle | ドミナントタックル | Tackle drives the ball carrier backward or clearly stops momentum. |
| `DEF.ASSIST_TACKLE` | Assist Tackle | アシストタックル | Additional defender materially contributes to a completed tackle. |

## Turnover

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `TURN.JACKAL` | Jackal | ジャッカル | Defender legally wins possession at the tackle area. |
| `TURN.INTERCEPTION` | Interception | インターセプト | Defender catches a pass intended for an opponent. |
| `TURN.COUNTER_RUCK` | Counter-ruck Turnover | カウンターラック | Defending team wins possession by driving through a formed ruck. |

## Ruck

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `RUCK.START` | Ruck Start | ラック開始 | A ruck is formed over the ball. |
| `RUCK.END` | Ruck End | ラック終了 | Ball leaves the ruck or play is stopped. |
| `RUCK.WON` | Ruck Won | ラック獲得 | Attacking team retains possession at the ruck. |
| `RUCK.LOST` | Ruck Lost | ラック喪失 | Attacking team loses possession at the ruck. |

## Maul

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `MAUL.START` | Maul Start | モール開始 | A maul is formed around the ball carrier. |
| `MAUL.END` | Maul End | モール終了 | Ball leaves the maul or play is stopped. |
| `MAUL.WON` | Maul Won | モール獲得 | Attacking team retains possession from the maul. |
| `MAUL.LOST` | Maul Lost | モール喪失 | Attacking team loses possession from the maul. |

## Scrum

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `SCRUM.START` | Scrum Start | スクラム開始 | Scrum sequence begins. |
| `SCRUM.WON` | Scrum Won | スクラム獲得 | Team wins usable possession from the scrum. |
| `SCRUM.LOST` | Scrum Lost | スクラム喪失 | Team loses possession from the scrum. |
| `SCRUM.RESET` | Scrum Reset | スクラム組み直し | Referee orders the scrum to be formed again. |

## Lineout

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `LINEOUT.START` | Lineout Start | ラインアウト開始 | Lineout sequence begins. |
| `LINEOUT.WON` | Lineout Won | ラインアウト獲得 | Throwing team wins controlled possession. |
| `LINEOUT.LOST` | Lineout Lost | ラインアウト喪失 | Throwing team fails to retain possession. |
| `LINEOUT.STEAL` | Lineout Steal | ラインアウトスティール | Non-throwing team wins controlled possession. |

## Penalty and Free Kick

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `PEN.CONCEDED` | Penalty Conceded | ペナルティ献上 | Team commits an infringement for which a penalty is awarded. |
| `FK.CONCEDED` | Free Kick Conceded | フリーキック献上 | Team commits an infringement for which a free kick is awarded. |

## Advantage

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `ADV.START` | Advantage Start | アドバンテージ開始 | Referee allows play to continue after an infringement. |
| `ADV.END` | Advantage End | アドバンテージ終了 | Advantage ends because sufficient benefit was gained or play returns to the infringement. |

## Discipline

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `CARD.YELLOW` | Yellow Card | イエローカード | Player is temporarily suspended. |
| `CARD.RED` | Red Card | レッドカード | Player is permanently sent off. |

## Scoring

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `SCORE.TRY` | Try | トライ | Ball is legally grounded in the opponents' in-goal. |
| `SCORE.PENALTY_TRY` | Penalty Try | ペナルティトライ | Try is awarded because foul play prevented a probable try. |
| `SCORE.CONVERSION_MADE` | Conversion Made | コンバージョン成功 | Conversion attempt is successful. |
| `SCORE.CONVERSION_MISSED` | Conversion Missed | コンバージョン失敗 | Conversion attempt is unsuccessful. |
| `SCORE.PENALTY_GOAL_MADE` | Penalty Goal Made | ペナルティゴール成功 | Penalty-goal attempt is successful. |
| `SCORE.PENALTY_GOAL_MISSED` | Penalty Goal Missed | ペナルティゴール失敗 | Penalty-goal attempt is unsuccessful. |
| `SCORE.DROP_GOAL_MADE` | Drop Goal Made | ドロップゴール成功 | Drop-goal attempt is successful. |
| `SCORE.DROP_GOAL_MISSED` | Drop Goal Missed | ドロップゴール失敗 | Drop-goal attempt is unsuccessful. |

## Match

| Event ID | English | 日本語 | Description |
|---|---|---|---|
| `MATCH.KICKOFF` | Kick-off | キックオフ | A half starts or play restarts after a score. |
| `MATCH.HALFTIME` | Half-time | ハーフタイム | First half ends. |
| `MATCH.FULLTIME` | Full-time | フルタイム | Match ends. |
| `MATCH.TMO_START` | TMO Review Start | TMOレビュー開始 | Television match official review begins. |
| `MATCH.TMO_END` | TMO Review End | TMOレビュー終了 | Television match official review ends. |

## Design Notes

- Redundant events were removed.
- `MATCH.WHISTLE` was removed because the whistle is an observation signal, not necessarily a rugby event by itself.
- `PEN.TAKEN` and `FK.TAKEN` were removed because the restart method is represented by the following carry, pass, kick, scrum, or lineout event.
- Pass reception is represented by `PASS.RECEPTION`; `RECEIVE.PASS` was removed as a duplicate.
- Defender beaten is represented by `ATT.DEFENDER_BEATEN`; the defensive duplicate was removed.
- Goal attempts use `KICK.GOAL_ATTEMPT`, while their outcomes are recorded under `SCORE.*`.
