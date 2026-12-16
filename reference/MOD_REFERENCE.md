# Mod pack reference

Field names, choices, defaults and limits for making a pack.

All packs use formatVersion 1, a required type and displayName, optional description and credits (empty by default), and an optional $schema. Workshop packs also show the Steam account that published them. Identity comes from the folder name, never an id field. Use 3-48 ASCII letters, digits, spaces (converted to underscores in the pack ID), hyphens or underscores, without a leading underscore. JSON comments (// and /* */) are allowed; unknown fields and duplicate keys are rejected with line, column and JSON path. preview.png is optional locally (oversized or invalid previews fall back to the placeholder icon with a warning) and required for Workshop (regular PNG of at most 1 MiB and 1-1024 pixels per axis; larger valid PNGs are automatically downscaled on upload). The game scans at most 128 local and 128 subscribed Workshop packs per kind. Hat and voice manifests are limited to 32 KiB; Workshop items must stay under 32 MiB in total.

## hat

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `$schema` | string, optional | up to 4096 characters | - | Optional editor hint: ../../_reference/<type>.schema.json. Ignored by the game. |
| `formatVersion` | integer | exactly 1 | - | Pack format version. Use 1. |
| `type` | string | exactly hat | - | Content kind: hat, voice, game-mode or item. Must match the kind folder. |
| `displayName` | string | up to 4096 source characters; 64 after text cleanup | - | Name shown to players. Rich-text tags are removed; capped at 64 characters. Must remain nonempty. |
| `description` | string, optional | up to 4096 source characters; 512 after text cleanup | - | Optional explanation shown to players. Defaults to empty. Rich-text tags are removed; capped at 512 characters. |
| `credits` | string, optional | up to 4096 source characters; 256 after text cleanup | - | Optional credit for the people and sources behind the pack, such as "Model by Sam (CC-BY 4.0)". Shown next to the pack in game. Defaults to empty. Rich-text tags are removed; capped at 256 characters. |
| `model` | object | - | - | The hat's model file and placement on the goat's head. Custom hats are visual only and replace the built-in hat; a hat that fails to load leaves the goat hatless. |
| `hidesHorns` | boolean, optional | - | - | Hide the goat's horns while the hat is worn, for hats that replace or clash with them. Defaults to false. |

## voice

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `$schema` | string, optional | up to 4096 characters | - | Optional editor hint: ../../_reference/<type>.schema.json. Ignored by the game. |
| `formatVersion` | integer | exactly 1 | - | Pack format version. Use 1. |
| `type` | string | exactly voice | - | Content kind: hat, voice, game-mode or item. Must match the kind folder. |
| `displayName` | string | up to 4096 source characters; 64 after text cleanup | - | Name shown to players. Rich-text tags are removed; capped at 64 characters. Must remain nonempty. |
| `description` | string, optional | up to 4096 source characters; 512 after text cleanup | - | Optional explanation shown to players. Defaults to empty. Rich-text tags are removed; capped at 512 characters. |
| `credits` | string, optional | up to 4096 source characters; 256 after text cleanup | - | Optional credit for the people and sources behind the pack, such as "Model by Sam (CC-BY 4.0)". Shown next to the pack in game. Defaults to empty. Rich-text tags are removed; capped at 256 characters. |
| `grunts` | array, optional | 0 to 16 entries | - | Optional relative .ogg or .wav paths inside the pack folder for impacts and dashes. Empty uses built-in sounds. Each clip: mono or stereo (mixed to mono), 8-96 kHz, volume evened out to match the built-in goat, at most 2 MiB and 2 seconds. Total decoded pack limit: 240 seconds. |
| `wails` | array, optional | 0 to 16 entries | - | Optional relative .ogg or .wav paths inside the pack folder for airborne launches. Empty uses built-in sounds. Each clip: mono or stereo (mixed to mono), 8-96 kHz, volume evened out to match the built-in goat, at most 2 MiB and 4 seconds. Total decoded pack limit: 240 seconds. |
| `falls` | array, optional | 0 to 16 entries | - | Optional relative .ogg or .wav paths inside the pack folder for fast falls. Empty uses built-in sounds. Each clip: mono or stereo (mixed to mono), 8-96 kHz, volume evened out to match the built-in goat, at most 2 MiB and 5 seconds. Total decoded pack limit: 240 seconds. |
| `deaths` | array, optional | 0 to 16 entries | - | Optional relative .ogg or .wav paths inside the pack folder for death. Empty uses built-in sounds. Each clip: mono or stereo (mixed to mono), 8-96 kHz, volume evened out to match the built-in goat, at most 2 MiB and 4 seconds. Total decoded pack limit: 240 seconds. |
| `volumeDb` | number, optional | -12 to 4 | - | Optional volume change in dB for every clip, relative to the built-in goat, from -12 (much quieter) to 4 (a bit louder). Defaults to 0. |

## Shared model block

Hats require model; items may add it. The same file and placement rules apply to both.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `file` | string | up to 4096 characters | - | Self-contained glTF 2.0 .glb file inside the pack folder, with one embedded binary buffer (no external or data URIs). Maximum 8 MiB, 20,000 triangles, 64 primitives, eight unique materials, 65,535 elements per accessor, 500,000 total accessor elements and node depth 32; no sparse accessors or Draco, meshopt or KTX/Basis compression. Opaque, alpha-cutout (MASK) and transparent (BLEND) materials are supported. Animations, cameras and lights in the file are ignored, and skinned models render in their static pose. Embed PNG or JPEG textures only, at most 2048 pixels per axis and 8,388,608 image pixels in total. Worn bounds must fit 25 metres per axis. Models are visual only and add no collision or gameplay. |
| `offset` | array, optional | 3 to 3 entries; each -5 to 5 | [0.0,0.0,0.0] | Position as x, y and z in metres from the hat or item attachment on the goat. Each axis is between -5 and 5. |
| `rotation` | array, optional | 3 to 3 entries; each -360 to 360 | [0.0,0.0,0.0] | Rotation as x, y and z in degrees relative to the attachment. Each axis is between -360 and 360. |
| `scale` | number, optional | 0 to 25 | 1.0 | Positive size multiplier, at most 25. Worn bounds must also fit 25 metres per axis. |

## item

Custom items can be mystery-box rewards or specific grants from modes. They never create direct pickups. The session can share at most 32 custom items, including items required by modes, whose complete definitions must fit within 48 KiB together. Ticked packs and items required by ticked modes are sent to other players. Required items enter the random pool only when ticked in Items. extends accepts a built-in item name. Omitted fields keep the built-in value, arrays replace the whole list and null removes an inherited field. The complete definition sent to other players has no extends.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `$schema` | string, optional | up to 4096 characters | - | Optional editor hint: ../../_reference/<type>.schema.json. Ignored by the game. |
| `formatVersion` | integer | exactly 1 | - | Pack format version. Use 1. |
| `type` | string | exactly item | - | Content kind: hat, voice, game-mode or item. Must match the kind folder. |
| `displayName` | string | up to 4096 source characters; 64 after text cleanup | - | Name shown to players. Rich-text tags are removed; capped at 64 characters. Must remain nonempty. |
| `description` | string, optional | up to 4096 source characters; 512 after text cleanup | - | Optional explanation shown to players. Defaults to empty. Rich-text tags are removed; capped at 512 characters. |
| `credits` | string, optional | up to 4096 source characters; 256 after text cleanup | - | Optional credit for the people and sources behind the pack, such as "Model by Sam (CC-BY 4.0)". Shown next to the pack in game. Defaults to empty. Rich-text tags are removed; capped at 256 characters. |
| `extends` | string, optional | up to 4096 characters | - | Built-in item name to copy settings from. Objects merge by field, arrays replace and null removes an inherited field. |
| `itemType` | string, optional | - | - | Whether the item is helpful, harmful or neutral: positive, negative or neutral. Required without extends. |
| `preventStacking` | boolean, optional | - | - | Prevent another award of this item while it is active. Defaults to false. |
| `weight` | number, optional | 0.1 to 10 | - | How often the mystery box picks this item compared with other items: 1 is normal, 2 is twice as often and 0.5 is half as often. Defaults to 1. |
| `presentation` | string, optional | a built-in item name | - | Built-in item whose pickup sound and goat visual are used. Omit for neither; null removes inherited sound and visual. |
| `model` | object, optional | - | - | Optional custom art worn on the goat while this item is active. Other players see it only through Workshop; while unavailable they see presentation art, or nothing if presentation is omitted. Null removes inherited custom art. |
| `pickupSound` | string, optional | up to 4096 characters | - | Optional pickup .ogg or .wav relative path inside the pack folder, replacing the presentation pickup sound. Mono or stereo (mixed to mono), 8,000-96,000 Hz, at most 2 MiB and 3 seconds. Volume is evened out to match the built-in pickup sounds. Other players hear it only through Workshop; otherwise they hear presentation, or nothing. Null removes an inherited file. |
| `durationSeconds` | number, optional | 0.1 to 600 | - | Seconds the item lasts. Omit it and the item lasts until untilHit ends it, until its effects end on their own, or until you are knocked out. Null removes an inherited duration. |
| `waitForGrounded` | boolean, optional | - | - | Wait until the goat lands before the item starts. Defaults to false. |
| `untilHit` | boolean, optional | - | - | End the item at your next successful hit, such as a damage boost that lasts one ram. Effects that change your own movement or controls, such as speed, cannot be used with it. Defaults to false. |
| `visual` | string, optional | - | - | Built-in art shown on the goat while the item lasts. It only changes looks. Null removes inherited art. |
| `effects` | array, optional | 1 to 32 entries | - | What the item does. Required without extends. An effects array replaces the full inherited array. |

**itemType choices**

- `neutral`: Neutral feedback and glow.
- `positive`: Positive feedback and glow.
- `negative`: Negative feedback and glow.

**visual choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

## game-mode

### Root fields

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `$schema` | string, optional | up to 4096 characters | - | Optional editor hint: ../../_reference/<type>.schema.json. Ignored by the game. |
| `formatVersion` | integer | exactly 1 | - | Pack format version. Use 1. |
| `type` | string | exactly game-mode | - | Content kind: hat, voice, game-mode or item. Must match the kind folder. |
| `displayName` | string | up to 4096 source characters; 64 after text cleanup | - | Name shown to players. Rich-text tags are removed; capped at 64 characters. Must remain nonempty. |
| `description` | string, optional | up to 4096 source characters; 512 after text cleanup | - | Optional explanation shown to players. Defaults to empty. Rich-text tags are removed; capped at 512 characters. |
| `credits` | string, optional | up to 4096 source characters; 256 after text cleanup | - | Optional credit for the people and sources behind the pack, such as "Model by Sam (CC-BY 4.0)". Shown next to the pack in game. Defaults to empty. Rich-text tags are removed; capped at 256 characters. |
| `extends` | string, optional | up to 4096 characters | - | Optional built-in mode pack name to inherit. Other mod packs cannot be extended. |
| `round` | object, optional | - | - | Round timer. Required without extends; partial overrides inherit the remaining fields. |
| `lives` | object, optional | - | - | Give each goat a limited number of lives, shown on the scoreboard and never below zero. Cannot be combined with score or negativeScores. Null switches to endless respawns and requires score and negativeScores. |
| `score` | string, optional | - | - | Score label for endless respawns: points or kills. Required without lives; forbidden with lives. |
| `negativeScores` | boolean, optional | - | - | Whether penalties can take scores below zero. Required without lives; forbidden with lives. |
| `rules` | object, optional | - | - | Rules keyed by stable type. Settings merge by field, arrays replace, and null removes an inherited rule. Added rules use the documented defaults. |
| `tieBreak` | object, optional | - | - | Either sudden-death for the game's usual sudden death, or an object with overtimeSeconds for extra time. Required without extends. |

**score choices**

- `points`: Display points awarded by the selected rules.
- `kills`: Display kills awarded by the selected rules.

### round fields

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `seconds` | number | 1 to 3600 | - | Round duration in seconds. Session round-time settings may override this. |

### lives fields

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `count` | integer | 1 to 10 | - | Lives per goat. Session starting-lives settings may override this. |
| `endWhenOneLeft` | boolean | - | false | End early when one goat or team remains. False ends only at the timer. |

### tieBreak fields

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `overtimeSeconds` | number | 5 to 600 | - | Extra play time in seconds to break a tie. |

Built-in extends names: `deathmatch`, `bounty`, `last-ram-standing`, `daredevil`, `juggernaut`, `hardest-hitter`, `chaos`, `king-of-the-hill`, `oddbell`, `bell-battle`, `giving-gifts`, `snow-fight`.

## Rules

Use `"rules": { "hill-control": { "radius": 9 } }`. Each key names one rule directly. Inherited fields merge, arrays replace, and null removes a base rule. Added rules use the defaults below for omitted settings. Empty default arrays still need entries where a rule requires them.

### knockout-award

Award points to the credited attacker for knockouts, with optional leader and role-holder bonuses.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `pointsPerKnockout` | integer, optional | 1 to 100 | 1 | Score awarded to the credited player for each knockout. |
| `leaderBonus` | integer, optional | 0 to 100 | 0 | Extra score for knocking out a highest-positive-score player in FFA or a member of the sole leading team. Zero disables the bonus. |
| `roleHolderBonus` | integer, optional | 0 to 100 | 0 | Extra score for knocking out the role holder, independent of score leadership. Zero disables the bonus. |

### knockout-penalty

Subtract points from every knockout victim, including uncredited deaths, during normal play and overtime.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `pointsLost` | integer, optional | 0 to 100 | 1 | Score lost on each death. negativeScores controls whether scores can fall below zero. |

### damage-dealt-award

Award the attacker one point per rounded damage dealt to another goat, including damage from their items.

No configurable fields. Use an empty object for this rule key.

### damage-taken-award

Award the victim one point per rounded damage from player-caused hits. Hazards placed by a player count; other self hits do not.

No configurable fields. Use an empty object for this rule key.

### charged-hit-grants-item

Give a charged ram victim a random item from the session item pool after a roulette spin.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `minimumCharge` | number, optional | 0 to 1 | 1.0 | Minimum ram charge ratio that grants the victim an item. 1 means full charge. |
| `minimumSpinSeconds` | number, optional | 0.05 to 5 | 0.2 | Minimum roulette spin in seconds. A longer hit pause keeps the roulette spinning until the goat can move again. |

### rotating-role

Rotate a role between eligible goats or teams. The holder is marked on screen.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `rotationIntervalSeconds` | number, optional | 1 to 300 | 10.0 | Seconds between role hand-offs during normal play. |
| `suddenDeathRotationIntervalSeconds` | number, optional | 1 to 300 | 6.0 | Seconds between role hand-offs during sudden death. |

### player-effects

Keep effects active while players match the chosen target.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `everyone` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. |
| `role-holder` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. Requires rotating-role. |
| `hill-holder` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. Requires hill-control. |
| `bell-carrier` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. Requires oddbell. |
| `score-leaders` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. Selects every goat tied for the highest individual score, also in teams, and nobody while all scores are equal. |
| `last-place` | array, optional | 1 to 10 entries | - | Effects that last while a goat matches this target. Each effect type may appear only once per target. Selects every goat tied for the lowest individual score, also in teams, and nobody while all scores are equal. |

### trigger-effects

When something happens, do something once: at round start, on knockouts, charged rams or a timer, apply effects such as hazards or a summoned goat, or grant an item.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `onKnockout` | array, optional | 0 to 10 entries | [] | Actions when a goat is knocked out. |
| `onRamHit` | array, optional | 0 to 10 entries | [] | Actions when a goat rams another goat at or above a charge. |
| `every` | array, optional | 0 to 10 entries | [] | Actions repeated on a timer for every goat matching a target. |
| `onRoundStart` | array, optional | 0 to 10 entries | [] | Actions once when each round's play begins, for every goat matching a target. |

### hill-control

Move a hill along the map route. Its holder earns points; recent attackers inside the hill get transfer priority.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `minStopSeconds` | number, optional | 0.1 to 120 | 5.0 | Shortest time the hill stays at each stop. The round is shared out across the map's stops, but the hill never stays shorter than this. |
| `maxStopSeconds` | number, optional | 0.1 to 120 | 20.0 | Longest time the hill stays at each stop. On maps with few stops the hill loops around again rather than waiting longer than this. |
| `glideSeconds` | number, optional | 0.1 to 30 | 4.5 | Seconds for each straight glide to the next stop, including the closing segment. |
| `tickSeconds` | number, optional | 0.05 to 10 | 0.5 | Seconds between score ticks while a goat holds the hill. |
| `pointsPerTick` | integer, optional | 1 to 100 | 1 | Points awarded to the hill holder on each tick. |
| `radius` | number, optional | 0.5 to 30 | 5.0 | Hill radius in metres along its ground plane. Occupants must also be within 3m vertically. |
| `rammerWindowSeconds` | number, optional | 0.05 to 10 | 2.0 | Seconds after the latest hit from another player during which the attacker gets first chance to take the hill if still inside. |

### oddbell

Carry one bell to earn points over time. A hit that leaves the carrier badly damaged knocks it loose; unsafe bells fall back onto safe ground.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `tickSeconds` | number, optional | 0.05 to 10 | 0.5 | Seconds between score ticks while carrying the bell. |
| `pointsPerTick` | integer, optional | 1 to 100 | 1 | Points awarded to the bell carrier on each tick. |
| `pickupRadius` | number, optional | 0.1 to 10 | 2.5 | Pickup distance in metres along the ground plane, with 3m vertical reach. |
| `dropDamagePercent` | number, optional | 0 to 500 | 60.0 | When another player hits the bell carrier and leaves them at this damage % or higher, the bell is knocked loose. |
| `dropperCooldownSeconds` | number, optional | 0 to 10 | 1.5 | Seconds after dropping before the previous carrier can pick up again. |
| `dropDistance` | number, optional | 0 to 20 | 3.5 | How far in metres a knocked-loose bell flies from its carrier. It lands closer when that spot is off the map. |
| `dropTossHeight` | number, optional | 0.05 to 20 | 2.0 | How high in metres a knocked-loose bell flies before falling back down. |
| `fallHeight` | number, optional | 0.1 to 200 | 50.0 | Metres above the selected safe-ground anchor. |
| `fallSeconds` | number, optional | 0.05 to 10 | 1.3 | Seconds for a respawning bell to fall to its landing spot, accelerating like a dropped object. |
| `fallSideDistance` | number, optional | 0 to 50 | 8.0 | How far to the side in metres a bell starts its fall from the sky, so it dives in at an angle. |
| `supportTolerance` | number, optional | 0.05 to 5 | 0.75 | Maximum change in support height in metres before a loose bell drops back in nearby. |

### bell-battle

Collect bells as points. Hits and knockouts make you drop some, and they fall back from the sky onto item spawn spots. Allows only non-scoring rules (player-effects, trigger-effects, rotating-role, charged-hit-grants-item) alongside it. Requires score points, negativeScores false, endless respawns, a round timer and an overtime tieBreak.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `startBellCount` | integer, optional | 1 to 64 | 6 | Bells spawned at round start. Must not exceed maxLooseBells. |
| `spawnIntervalSeconds` | number, optional | 0.05 to 120 | 4.0 | Seconds between attempts to add one new bell while below the loose/falling cap. |
| `maxLooseBells` | integer, optional | 1 to 64 | 10 | Maximum loose and falling bells for timed spawns. Releasing held bells may exceed this cap. |
| `scatterRadius` | number, optional | 0 to 30 | 2.0 | Bells land around the map's item spawn spots. This adds extra spread in metres around each spot. |
| `spotSearchAttempts` | integer, optional | 1 to 64 | 24 | Attempts to find a safe landing spot for each bell. |
| `minimumBellSpacing` | number, optional | 0 to 20 | 2.0 | Preferred horizontal spacing in metres between loose/falling landing spots. Best effort on small maps. |
| `minimumDropDamagePercent` | number, optional | 0 to 500 | 50.0 | When another player hits you, you only drop bells if the hit leaves you at this damage % or higher. Weaker hits still add damage. |
| `heavyDamagePercent` | number, optional | 0 to 500 | 120.0 | When another player hits you and leaves you at this damage % or higher, you drop one extra bell. |
| `hardHitMinimumCharge` | number, optional | 0 to 1 | 0.5 | A hit charged at least this much (0 to 1, where 1 is full charge) drops one extra bell. |
| `dropDistance` | number, optional | 0 to 20 | 4.0 | How far in metres bells fly out of a goat that gets hit. They land closer when that spot is off the map. |
| `dropTossHeight` | number, optional | 0.05 to 20 | 2.5 | How high in metres bells fly out of a goat that gets hit before falling back down. |
| `knockoutDropCount` | integer, optional | 0 to 64 | 3 | The most bells you drop when knocked out. You keep the rest. |
| `pickupRadius` | number, optional | 0.1 to 10 | 1.5 | Pickup radius in metres along the ground plane, with the shared 3m vertical reach. |
| `botCombatRadius` | number, optional | 0 to 30 | 4.0 | Bots may stop collecting to fight an opponent within this distance in metres. |
| `fallHeight` | number, optional | 0.1 to 200 | 50.0 | Metres above the safe landing spot where each bell begins its fall. |
| `fallSeconds` | number, optional | 0.05 to 10 | 1.3 | Seconds for a bell to fall to its landing spot, accelerating like a dropped object. |
| `fallSideDistance` | number, optional | 0 to 50 | 8.0 | How far to the side in metres a bell starts its fall from the sky, so it dives in at an angle. |
| `fallStaggerSeconds` | number, optional | 0 to 5 | 0.3 | Seconds between each bell when several fall from the sky at once, such as at round start. |
| `supportTolerance` | number, optional | 0.05 to 5 | 0.75 | Maximum change in support height in metres before a loose bell drops back in nearby. |
| `beaconHeight` | number, optional | 0.1 to 20 | 3.0 | Height in metres of the marker above a loose bell. The camera does not follow loose bells. |

### gift-giving

Everyone starts with gifts and the fewest gifts wins. Hitting a goat hands it your gifts, and getting knocked out lands you extra ones. Allows only non-scoring rules (player-effects, trigger-effects, rotating-role, charged-hit-grants-item) alongside it. Requires score points, negativeScores false and endless respawns.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `startingGifts` | integer, optional | 1 to 99 | 5 | Gifts every goat starts the round with. Goats who join mid-round arrive with this many too. |
| `giftsPerHit` | integer, optional | 1 to 99 | 1 | Gifts you hand to a goat each time you hit it, including with your items. You can only give gifts you still have. |
| `knockoutGifts` | integer, optional | 0 to 99 | 2 | Extra gifts a goat gets each time it is knocked out, however it happened. 0 turns this off. |

### snow-fight

Drop snowmen from the sky across item spawn spots and earn points for destroying them. Snowmen placed by the Snowman item do not score, and melted snowmen are replaced without scoring. Allows only non-scoring rules (player-effects, trigger-effects, rotating-role, charged-hit-grants-item) alongside it. Requires score points, negativeScores false, endless respawns and a round timer.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `baseSnowmen` | integer, optional | 1 to 16 | 2 | How many snowmen stay on the map at once in a 2-player round. Cannot be higher than maxSnowmen. |
| `extraSnowmenPerPlayer` | number, optional | 0 to 4 | 0.5 | Extra snowmen added for each player beyond 2, rounded to the nearest whole number. |
| `maxSnowmen` | integer, optional | 1 to 16 | 6 | The most snowmen the mode keeps on the map at once, no matter how many players are in the round. |
| `respawnDelaySeconds` | number, optional | 0 to 60 | 3.0 | Seconds after a snowman is destroyed or melts before a new one drops from the sky. |
| `spawnStaggerSeconds` | number, optional | 0 to 10 | 0.35 | Seconds between each snowman when several drop from the sky at once, such as at round start. |
| `scatterRadius` | number, optional | 0 to 30 | 2.0 | Snowmen land around the map's item spawn spots. This adds extra spread in metres around each spot. |
| `spotSearchAttempts` | integer, optional | 1 to 64 | 24 | How many spots the game checks to find clear ground for a dropping snowman. |
| `minimumSnowmanSpacing` | number, optional | 0 to 30 | 5.0 | Preferred distance in metres to keep between snowmen when picking a landing spot. |
| `minimumGoatSpacing` | number, optional | 0 to 30 | 5.0 | Preferred distance in metres to keep away from goats when dropping a new snowman. |
| `pointsPerSnowman` | integer, optional | 1 to 99 | 1 | Points earned when you destroy a snowman spawned by this mode. Snowmen placed by the Snowman item do not score. |
| `botCombatRadius` | number, optional | 0 to 30 | 4.5 | Distance in metres at which bots stop hunting snowmen to fight a nearby opponent. |

## Player effects

player-effects is keyed by target, such as `"player-effects": { "role-holder": [{ "type": "speed", "multiplier": 1.3 }] }`. With extends, null removes an inherited target. Only goats taking part in the round count; summoned and eliminated goats are excluded. Effects pause on knockout and return after respawning if the goat still matches the target. Score targets compare each player's individual scoreboard value even in team modes.

## Triggers

trigger-effects lists triggers in `onKnockout`, `onRamHit`, `every` and `onRoundStart`. Every trigger can apply trigger `effects`, give an `item`, or both, such as `{ "seconds": 20, "item": "random" }`. onRoundStart fires once when each round's play begins. onKnockout with who victim fires when the goat respawns, so use it for respawn items.

**onKnockout entries**

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `effects` | array, optional | 0 to 10 entries | [] | Actions applied once when the trigger fires, such as damage, knockback or a world event. Defaults to none. |
| `item` | string, optional | a built-in item name, local:<folder>, workshop:<file-id> or random | - | Item to give when the trigger fires: a built-in item name, local:<folder>, workshop:<file-id>, or random to spin the normal item roulette. Omit it to give nothing. A goat already holding a non-stacking copy, or already spinning, gets nothing. Custom items are shared automatically, but enter the random pool only when ticked in Items. |
| `who` | string | - | "attacker" | Who receives the actions. Attacker means the credited goat; uncredited knockouts skip it. |

**who choices**

- `attacker`: The goat that dealt the hit or was credited with the knockout.
- `victim`: The goat that was hit or knocked out. Knockout actions wait until the victim respawns.

**onRamHit entries**

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `effects` | array, optional | 0 to 10 entries | [] | Actions applied once when the trigger fires, such as damage, knockback or a world event. Defaults to none. |
| `item` | string, optional | a built-in item name, local:<folder>, workshop:<file-id> or random | - | Item to give when the trigger fires: a built-in item name, local:<folder>, workshop:<file-id>, or random to spin the normal item roulette. Omit it to give nothing. A goat already holding a non-stacking copy, or already spinning, gets nothing. Custom items are shared automatically, but enter the random pool only when ticked in Items. |
| `who` | string | - | "attacker" | Who receives the actions. |
| `minimumCharge` | number, optional | 0 to 1 | 1.0 | Minimum ram charge that fires the trigger. 0 fires on every ram; 1 needs a full charge. |

**who choices**

- `attacker`: The goat that dealt the hit or was credited with the knockout.
- `victim`: The goat that was hit or knocked out. Knockout actions wait until the victim respawns.

**every entries**

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `effects` | array, optional | 0 to 10 entries | [] | Actions applied once when the trigger fires, such as damage, knockback or a world event. Defaults to none. |
| `item` | string, optional | a built-in item name, local:<folder>, workshop:<file-id> or random | - | Item to give when the trigger fires: a built-in item name, local:<folder>, workshop:<file-id>, or random to spin the normal item roulette. Omit it to give nothing. A goat already holding a non-stacking copy, or already spinning, gets nothing. Custom items are shared automatically, but enter the random pool only when ticked in Items. |
| `target` | string, optional | - | "everyone" | Which goats receive the actions. role-holder requires rotating-role, hill-holder requires hill-control and bell-carrier requires oddbell. |
| `seconds` | number, optional | 1 to 600 | 20.0 | Seconds between firings during play. The first firing is one interval after the round starts. |

**target choices**

- `role-holder`: The rotating role holder. Requires rotating-role.
- `hill-holder`: The current hill holder. Requires hill-control.
- `bell-carrier`: The current Oddbell carrier. Requires oddbell.
- `score-leaders`: Every eligible player tied for the highest individual scoreboard score, also in teams. Selects nobody while every eligible contestant has the same score.
- `last-place`: Every eligible player tied for the lowest individual scoreboard score, also in teams. Selects nobody while every eligible contestant has the same score.
- `everyone`: Every goat playing the round, except summoned and eliminated goats.

**onRoundStart entries**

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `effects` | array, optional | 0 to 10 entries | [] | Actions applied once when the trigger fires, such as damage, knockback or a world event. Defaults to none. |
| `item` | string, optional | a built-in item name, local:<folder>, workshop:<file-id> or random | - | Item to give when the trigger fires: a built-in item name, local:<folder>, workshop:<file-id>, or random to spin the normal item roulette. Omit it to give nothing. A goat already holding a non-stacking copy, or already spinning, gets nothing. Custom items are shared automatically, but enter the random pool only when ticked in Items. |
| `target` | string, optional | - | "everyone" | Which goats receive the actions. role-holder requires rotating-role, hill-holder requires hill-control and bell-carrier requires oddbell. |

**target choices**

- `role-holder`: The rotating role holder. Requires rotating-role.
- `hill-holder`: The current hill holder. Requires hill-control.
- `bell-carrier`: The current Oddbell carrier. Requires oddbell.
- `score-leaders`: Every eligible player tied for the highest individual scoreboard score, also in teams. Selects nobody while every eligible contestant has the same score.
- `last-place`: Every eligible player tied for the lowest individual scoreboard score, also in teams. Selects nobody while every eligible contestant has the same score.
- `everyone`: Every goat playing the round, except summoned and eliminated goats.

## Continuous effects

Used in player-effects targets. Each effect has a required `type` plus the fields below. Stat multipliers multiply the normal value and use priority 0. On/off effects have no settings. Different targets stack; duplicate effect types within one target are rejected.

### speed

Multiply movement speed.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Movement speed multiplier. 1 keeps normal speed. |

### turn-speed

Multiply steering speed.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Steering speed multiplier. 1 keeps normal turning. |

### gravity

Multiply gravity force for a moon party or heavier goats.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Gravity force multiplier. 0 removes gravity force; 1 is normal. |

### outgoing-damage

Multiply damage dealt to other goats.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Outgoing damage multiplier. 1 keeps normal damage. |

### incoming-damage

Multiply damage received.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Incoming damage multiplier. 0 prevents damage. |

### knockback-taken

Multiply how far hits launch the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Defensive force multiplier for knockback received. 0 resists all force. |

### knockback-immunity

Prevent knockback while targeted.

No settings beyond `type`.

### gravity-disabled

Disable gravity while targeted.

No settings beyond `type`.

### charge-rate

Multiply charge rate.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Charge rate multiplier. Larger values charge faster. |

### air-control

Multiply how hard the goat can steer in the air.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Steering control in the air. Larger values steer harder mid-air; 0 removes air steering. |

### air-dash

Add extra dashes the goat can make in the air before landing. They are ready to use straight away.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `extraDashes` | integer, optional | 1 to 5 | 1 | Extra dashes the goat can make in the air before landing. |

### scale

Multiply size, stacking with items. Size changes slow smoothly to a stop and play the usual size-change sound and animation.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number, optional | 0.1 to 5 | 1.5 | Scale multiplier stacked onto the player's current size. Overlapping size effects multiply. |
| `tweenSeconds` | number, optional | 0 to 2 | 0.2 | Time to ease into/out of the scaled size. |

### wings

Allow hops and add lift to grounded charged rams. Add a visual effect for wings art.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hopSpeed` | number, optional | 0.01 to 60 | 28.0 | Hop launch speed in metres per second. Replaces falling velocity on each flap. |
| `hopAngle` | number, optional | 1 to 89 | 55.0 | Hop angle above the player's horizontal movement plane, in degrees. |
| `hopCooldownSeconds` | number, optional | 0.01 to 10 | 0.45 | Seconds between grounded or airborne hops. There is no hop count limit. |
| `chargedLift` | number, optional | 0 to 60 | 18.0 | Extra upward launch speed at full charge. Weaker grounded rams get proportionally less lift. |

### groggy-controls

Make steering backwards, with a chance to flip every time the goat lets go and presses movement again. Steering also wanders and turns sluggishly, and walking or dashing too far in one go trips the goat over.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `flipChance` | number, optional | 0 to 1 | 0.5 | Chance from 0 to 1 that steering flips between backwards and normal each time the goat lets go of movement and presses it again. Steering starts backwards. |
| `swayAngle` | number, optional | 0 to 90 | 35.0 | How far steering wanders either side of the held direction, in degrees. |
| `swayFrequency` | number, optional | 0 to 10 | 0.7 | How quickly steering wanders, in cycles per second. |
| `steeringResponse` | number, optional | 0.1 to 60 | 4.0 | How quickly steering catches up with the held direction. Lower values feel more sluggish. |
| `stumbleDistanceMin` | number, optional | 0.5 to 100 | 12.0 | Shortest distance in metres the goat can walk or dash in one go before it trips. Letting go of movement starts the count again. |
| `stumbleDistanceMax` | number, optional | 0.5 to 100 | 30.0 | Longest distance in metres the goat can walk or dash in one go before it trips. Each trip picks a new distance between the shortest and longest. |
| `stumbleSeconds` | number, optional | 0.1 to 5 | 0.9 | Seconds the goat tumbles over before it can get back up. |
| `stumbleSpinSpeed` | number, optional | 0 to 2000 | 540.0 | How fast the goat spins when it trips, in degrees per second. |
| `stumbleHopSpeed` | number, optional | 0 to 30 | 4.0 | How high the goat pops up when it trips. |
| `stumbleMaxRollSpeed` | number, optional | 0 to 100 | 15.0 | Fastest the goat keeps rolling when it trips, in metres per second. A trip while walking keeps its speed; a trip mid-dash slows down to this. |

### ground-hover

Disable gravity and follow the ground at a chosen height.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hoverHeight` | number, optional | 0 to 5 | 0.35 | Height in metres above the ground. |
| `recoveryProbeHeight` | number, optional | 0 to 10 | 3.0 | Height in metres above the goat's feet where the downward ground search starts. |
| `groundProbeDistance` | number, optional | 0 to 50 | 25.0 | How far to search downward for ground, in metres. |
| `maximumCorrectionSpeed` | number, optional | 0 to 50 | 12.0 | Maximum up or down movement speed in metres per second while following the ground. Horizontal ram movement stays the same. |

### spiked

Pop an unused death-save balloon on contact. Does not add collision damage or art.

No settings beyond `type`.

### bubble-shield

Absorb one hit and knock nearby goats away. Replenishes only on a new targeting period or reset.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `shockwaveRadius` | number, optional | 0.1 to 30 | 6.0 | Radius in meters around the shielded player that the pop shockwave reaches. |
| `shockwaveForce` | number, optional | 0 to 200 | 60.0 | Knockback force applied to a goat at the centre of the shockwave. |
| `edgeForceMultiplier` | number, optional | 0 to 1 | 0.5 | Force multiplier at the shockwave's edge. Players in between are scaled linearly toward it. |
| `minimumLaunchSpeed` | number, optional | 0 to 60 | 25.0 | Minimum horizontal launch speed in m/s for every goat the shockwave reaches. Damage scaling and defense can only push goats faster than this, so low-damage goats are still knocked clear. |
| `upwardBias` | number, optional | 0 to 1 | 0.3 | How much the shockwave pushes upward as well as outward. |

### forward-traction

Steer forward with an optional minimum throttle.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `minimumThrottle` | number, optional | 0 to 1 | 0.0 | Minimum fraction of modified movement speed, including with no input. Zero allows stopping. |

### periodic-self-damage

Apply damage to the selected goat at regular intervals.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `damagePerTick` | number, optional | 0.1 to 100 | 2.0 | Damage applied per tick. |
| `tickIntervalSeconds` | number, optional | 0.1 to 60 | 1.0 | Seconds between each damage tick. |

### collision-damage

Deal damage on body contact and optionally counter incoming charges.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the same contact-damage setting. Higher values win. |
| `enableCollisionDamageVsPlayers` | boolean, optional | - | true | Allows repeated collision contacts to damage other players while this effect is active. |
| `flatDamage` | number, optional | 0 to 100 | 6.0 | Flat damage added after speed-based damage, before this effect's multiplier. |
| `collisionDamageMultiplier` | number, optional | 0 to 5 | 1.0 | Multiplier applied to collision damage after the flat damage is added. 1 leaves it unchanged. |
| `perTargetCooldownSeconds` | number, optional | 0 to 10 | 0.25 | Minimum time before this attacker can damage the same player again through collision. |
| `counterChargeAttacks` | boolean, optional | - | true | When enabled, an incoming dash charge is cancelled and contact damage is dealt back to the attacker instead of flinging this player. |
| `chargeCounterMaxForce` | number, optional | 0 to 200 | 45.0 | Maximum incoming charge force this player can absorb. Stronger charges still fling this player, but the attacker still takes contact damage. |

### collision-knockback

Apply configured force and recoil on body contact.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the same contact-knockback setting. Higher values win. |
| `enableCollisionKnockback` | boolean, optional | - | true | Replaces normal ram force with the configured collision force while this effect is active. |
| `collisionKnockbackForce` | number, optional | 0 to 200 | 28.0 | Force applied on body contact while this effect is active. |
| `collisionKnockbackUpwardBias` | number, optional | 0 to 1 | 0.12 | Upward component added to the direction of forced collision knockback. 0 is flat; 1 is strongly upward. |
| `selfRecoilForce` | number, optional | 0 to 100 | 6.0 | Speed applied back to the attacker in the opposite direction after a forced collision hit. |
| `selfRecoilSeconds` | number, optional | 0 to 5 | 0.0 | Seconds the attacker recoils after a forced collision hit. Steering and forward movement pause during recoil. 0 keeps normal movement. |

### collision-hitstop

Change how strongly and how long body contact pauses movement.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the minimum hit-pause duration. Higher values win. |
| `hitstopForceMultiplier` | number, optional | 0 to 3 | 1.8 | Multiply how strongly the hit pauses movement. 1 keeps the usual strength. |
| `hitstopMinSeconds` | number, optional | 0 to 0.25 | 0.06 | Minimum movement-pause duration in seconds for hits while this effect is active. |

### charge-lock

Prevent manual charging and dashing while preserving normal movement.

No settings beyond `type`.

### visual

Show built-in art on the goat, such as chilli flames. It only changes looks.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `visualTag` | string | - | - | Built-in art shown on the goat until the effect ends. It only changes looks. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

## Trigger effects

Used in trigger-effects and items. Applied to the chosen goats when the trigger fires; some, such as sticky-bomb or death-save, then last until they end on their own. Each effect has a required `type` plus the fields below.

### damage

Add damage percent to the goat, or heal it.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `amount` | integer | 1 to 300 | - | Damage percent added to the goat, or removed from it when heal is enabled. |
| `heal` | boolean, optional | - | false | Remove damage instead of adding it. |

### knockback

Launch the goat away from the other goat in the trigger, or along its facing on timers and respawns.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `force` | number, optional | 0 to 400 | 160.0 | Base knockback force applied along the base direction. |
| `sidewaysAmount` | number, optional | -1 to 1 | 0.2 | How much of the base force is applied sideways (-1 left, 1 right). |
| `upwardAmount` | number, optional | 0 to 1 | 1.0 | How much of the base force is applied upward (0 none, 1 equal to base force). |
| `sidewaysRandomness` | number, optional | 0 to 1 | 0.2 | Random variation added to sidewaysAmount each hit. |
| `upwardRandomness` | number, optional | 0 to 1 | 0.0 | Random variation added to upwardAmount each hit. |

### world-event

Start a built-in world event by name. The event is global; starting an active event restarts it.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `event` | string | a built-in world event name | - | Built-in world event to start. Starting an active event restarts its duration. |

### spawn-hazard

Spawn a named built-in hazard. It belongs to the goat that caused it: in a trigger, the other goat; on timers and at round start, the affected goat itself.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `origin` | string, optional | - | "at-target" | Where to place the hazard relative to the affected goat and the goat that caused it. |
| `spawnCount` | integer, optional | 1 to 16 | 1 | Number of hazards spawned. |
| `spawnRadius` | number, optional | 0 to 30 | 3.0 | Placement radius in meters. |
| `yOffset` | number, optional | -10 to 10 | 0.0 | Vertical spawn offset in meters. |
| `groundProbeDistance` | number, optional | 0.1 to 50 | 4.0 | How far to search downward in metres when origin is beneath-target. Ground anywhere under the goat's feet counts, including a ledge it is standing on the edge of. |

**origin choices**

- `at-target`: At the affected goat's position.
- `at-caster`: At the position of the goat that caused the effect.
- `around-target`: At random positions around the affected goat.
- `beneath-target`: On the ground beneath or near the affected goat.

### hazard-on-charge

Arm a hazard drop for the goat's next grounded dash.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `maximumArmedSeconds` | number, optional | 0 to 600 | 0.0 | Maximum time the effect stays armed in seconds. 0 keeps it armed until the next grounded dash. |
| `groundProbeDistance` | number, optional | 0.1 to 50 | 4.0 | How far below the player, in meters, to search for ground to place the hazard on. |

### hazard-on-impact

Arm a hazard spawn for a qualifying impact.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `minimumImpactSpeed` | number, optional | 0 to 200 | 24.0 | Minimum hit force or speed needed to trigger the equipped effect. |
| `maximumArmedSeconds` | number, optional | 0 to 600 | 0.0 | Maximum time the effect stays armed. 0 keeps it armed until a qualifying impact or player death. |
| `spawnAtHitstopEnd` | boolean, optional | - | false | Wait until the affected goat's hit pause ends before spawning the hazard. Otherwise spawn it on contact. |
| `positionOffset` | array, optional | 3 to 3 entries; each -100 to 100 | [0.0,0.5,0.0] | World-space x, y and z offset in meters. |

### sticky-bomb

Equip a bomb that passes between goats and explodes when its fuse runs out.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `fuseSeconds` | number, optional | 0.1 to 60 | 10.0 | Seconds until detonation on a fresh award or when another award restarts the equipped bomb's fuse. |
| `knockbackForce` | number, optional | 0 to 400 | 80.0 | Detonation knockback force. |
| `explosionDamage` | number, optional | 0 to 300 | 25.0 | Detonation damage percent. |
| `upwardAmount` | number, optional | 0 to 3 | 0.5 | How much the explosion pushes upward as well as outward. |
| `visualTag` | string, optional | - | "sticky-bomb-fuse" | Built-in art shown on the goat carrying the bomb. |
| `transferBonusSeconds` | number, optional | 0 to 10 | 0.15 | Bonus seconds added to the fuse when the bomb passes between players, allowing for connection delay. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

### grappling-hook

Pull the closest enemy toward the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `pullSpeed` | number, optional | 0.01 to 100 | 22.0 | Pull speed in metres per second. |
| `maxDurationSeconds` | number, optional | 0.01 to 10 | 1.5 | Maximum pull duration in seconds, including time spent blocked by scenery. |
| `arrivalGap` | number, optional | 0.01 to 10 | 1.0 | Gap in metres between the two goats' bodies when the pull ends. |
| `maxRange` | number, optional | 0 to 200 | 0.0 | Furthest victim in metres from the picker. 0 means any distance. Teammates are never targeted. |

### summon-goat

Spawn a named built-in summoned goat on the goat's side.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `summonPrefab` | string | a built-in summoned goat name | - | Built-in summoned goat name, such as robo-ram. |
| `startingDamage` | number, optional | 0 to 300 | 0.0 | Starting damage percent on the summoned goat. 100 means 100%. |
| `spawnRadius` | number, optional | 0.5 to 30 | 3.0 | Maximum distance in metres from the affected goat to place the summoned goat. |
| `minimumDistance` | number, optional | 0 to 30 | 1.5 | Minimum placement distance in meters. |
| `placementAttempts` | integer, optional | 1 to 64 | 12 | Maximum arena placement attempts. |
| `surfaceOffset` | number, optional | 0 to 10 | 0.5 | Height above the sampled surface in meters. |

### death-save

Prevent one death and return the goat to the arena.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `visualTag` | string, optional | - | "death-save-balloon" | Built-in art shown on the goat while its death save is ready. |
| `holdingLifetimeSeconds` | number, optional | 0.05 to 600 | 20.0 | Seconds the unused death save remains equipped. Once elapsed, it expires the next time the player is grounded. |
| `recoveryInvincibilitySeconds` | number, optional | 0 to 30 | 3.0 | Seconds of invincibility after landing. The goat cannot be hit during the lift or drop. |
| `recoveryFloatSpeed` | number, optional | 0.1 to 100 | 16.0 | Average lift speed in meters per second along the balloon's path: straight up from the knockout, then across to the spawn. Knockouts further away take longer to carry back. |
| `recoveryMinFloatSeconds` | number, optional | 0.05 to 10 | 1.2 | Shortest lift in seconds, so knockouts right beside the spawn still read as a rescue. |
| `recoveryFloatArcHeight` | number, optional | 0 to 30 | 1.5 | Extra vertical arc in meters while rising to the release point. |
| `recoveryReleaseY` | number, optional | -10000 to 10000 | 30.0 | Height on the map's vertical Y axis where the balloon releases the goat above its return point. |
| `recoveryFloatEase` | string, optional | - | "in-out-sine" | How the rescue flight speeds up or slows down. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

**recoveryFloatEase choices**

- `linear`: Constant speed.
- `in-sine`: Accelerate smoothly.
- `out-sine`: Decelerate smoothly.
- `in-out-sine`: Accelerate and decelerate smoothly.

### magnet-pull

Turn other goats toward the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `attractionDelaySeconds` | number, optional | 0 to 5 | 0.35 | Delay in seconds before players begin turning toward the picker. |
| `rotateTowardPickerSeconds` | number, optional | 0 to 5 | 0.55 | Seconds to turn toward the picker in the player's gravity plane. Use 0 for an instant snap. |
| `holdFacingSeconds` | number, optional | 0 to 5 | 0.25 | How long players remain forced to face the picker after the turn completes. |

### delayed-knockback

Launch the goat after a delay.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `delaySeconds` | number, optional | 0 to 30 | 2.0 | Seconds before the knockback fires. |
| `force` | number, optional | 0 to 400 | 80.0 | How hard the goat is launched. |
| `useCasterDirection` | boolean, optional | - | true | If true, launch away from the goat that caused the effect. |
| `upwardAmount` | number, optional | 0 to 1 | 0.3 | How much the launch points upward. 0 is flat; 1 launches at about 45 degrees. |

## Item effects

Use these in an item's effects array. They all start together and last as long as the item: until its durationSeconds runs out, until untilHit ends it, or until the goat is knocked out. An item without durationSeconds ends sooner only when every effect ends on its own. Operation and priority, visual removal, size-change speed curves and custom knockback directions can be set only in items. multiplier supplies the amount for the chosen operation.

### speed

Multiply movement speed.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Movement speed multiplier. 1 keeps normal speed. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### turn-speed

Multiply steering speed.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Steering speed multiplier. 1 keeps normal turning. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### gravity

Multiply gravity force for a moon party or heavier goats.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Gravity force multiplier. 0 removes gravity force; 1 is normal. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### outgoing-damage

Multiply damage dealt to other goats.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Outgoing damage multiplier. 1 keeps normal damage. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### incoming-damage

Multiply damage received.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Incoming damage multiplier. 0 prevents damage. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### knockback-taken

Multiply how far hits launch the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Defensive force multiplier for knockback received. 0 resists all force. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### knockback-immunity

Prevent knockback while targeted.

No settings beyond `type`.

### gravity-disabled

Disable gravity while targeted.

No settings beyond `type`.

### charge-rate

Multiply charge rate.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0.1 to 10 | 1.0 | Charge rate multiplier. Larger values charge faster. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### air-control

Multiply how hard the goat can steer in the air.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number | 0 to 10 | 1.0 | Steering control in the air. Larger values steer harder mid-air; 0 removes air steering. |
| `operation` | string, optional | - | "multiply" | How to change the stat. multiplier supplies the amount. |
| `priority` | integer, optional | -10000 to 10000 | 0 | Priority when several effects replace the same stat. Higher values win; equal values use the last applied change. |

**operation choices**

- `add-flat`: Add the amount to the normal value.
- `additive-percent`: Add a fraction of the normal value. 0.5 adds 50%.
- `multiply`: Multiply the normal value by the amount.
- `post-multiply`: Multiply the result after add-flat, additive-percent and multiply changes.
- `override`: Replace the normal value with the amount.
- `min-clamp`: Keep the value at or above the amount.
- `max-clamp`: Keep the value at or below the amount.

### air-dash

Add extra dashes the goat can make in the air before landing. They are ready to use straight away.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `extraDashes` | integer, optional | 1 to 5 | 1 | Extra dashes the goat can make in the air before landing. |

### scale

Multiply size, stacking with items. Size changes slow smoothly to a stop and play the usual size-change sound and animation.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `multiplier` | number, optional | 0.1 to 5 | 1.5 | Scale multiplier stacked onto the player's current size. Overlapping size effects multiply. |
| `tweenSeconds` | number, optional | 0 to 2 | 0.2 | Time to ease into/out of the scaled size. |
| `steps` | integer, optional | 1 to 8 | 1 | How many quick pops the size change is split into when it starts. 1 is one smooth change. Wearing off is always smooth. |
| `ease` | string, optional | - | "out-sine" | How the size change speeds up or slows down. |

**ease choices**

- `linear`: Constant speed.
- `in-sine`: Accelerate smoothly.
- `out-sine`: Decelerate smoothly.
- `in-out-sine`: Accelerate and decelerate smoothly.

### wings

Allow hops and add lift to grounded charged rams. Add a visual effect for wings art.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hopSpeed` | number, optional | 0.01 to 60 | 28.0 | Hop launch speed in metres per second. Replaces falling velocity on each flap. |
| `hopAngle` | number, optional | 1 to 89 | 55.0 | Hop angle above the player's horizontal movement plane, in degrees. |
| `hopCooldownSeconds` | number, optional | 0.01 to 10 | 0.45 | Seconds between grounded or airborne hops. There is no hop count limit. |
| `chargedLift` | number, optional | 0 to 60 | 18.0 | Extra upward launch speed at full charge. Weaker grounded rams get proportionally less lift. |

### groggy-controls

Make steering backwards, with a chance to flip every time the goat lets go and presses movement again. Steering also wanders and turns sluggishly, and walking or dashing too far in one go trips the goat over.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `flipChance` | number, optional | 0 to 1 | 0.5 | Chance from 0 to 1 that steering flips between backwards and normal each time the goat lets go of movement and presses it again. Steering starts backwards. |
| `swayAngle` | number, optional | 0 to 90 | 35.0 | How far steering wanders either side of the held direction, in degrees. |
| `swayFrequency` | number, optional | 0 to 10 | 0.7 | How quickly steering wanders, in cycles per second. |
| `steeringResponse` | number, optional | 0.1 to 60 | 4.0 | How quickly steering catches up with the held direction. Lower values feel more sluggish. |
| `stumbleDistanceMin` | number, optional | 0.5 to 100 | 12.0 | Shortest distance in metres the goat can walk or dash in one go before it trips. Letting go of movement starts the count again. |
| `stumbleDistanceMax` | number, optional | 0.5 to 100 | 30.0 | Longest distance in metres the goat can walk or dash in one go before it trips. Each trip picks a new distance between the shortest and longest. |
| `stumbleSeconds` | number, optional | 0.1 to 5 | 0.9 | Seconds the goat tumbles over before it can get back up. |
| `stumbleSpinSpeed` | number, optional | 0 to 2000 | 540.0 | How fast the goat spins when it trips, in degrees per second. |
| `stumbleHopSpeed` | number, optional | 0 to 30 | 4.0 | How high the goat pops up when it trips. |
| `stumbleMaxRollSpeed` | number, optional | 0 to 100 | 15.0 | Fastest the goat keeps rolling when it trips, in metres per second. A trip while walking keeps its speed; a trip mid-dash slows down to this. |

### ground-hover

Disable gravity and follow the ground at a chosen height.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hoverHeight` | number, optional | 0 to 5 | 0.35 | Height in metres above the ground. |
| `recoveryProbeHeight` | number, optional | 0 to 10 | 3.0 | Height in metres above the goat's feet where the downward ground search starts. |
| `groundProbeDistance` | number, optional | 0 to 50 | 25.0 | How far to search downward for ground, in metres. |
| `maximumCorrectionSpeed` | number, optional | 0 to 50 | 12.0 | Maximum up or down movement speed in metres per second while following the ground. Horizontal ram movement stays the same. |

### spiked

Pop an unused death-save balloon on contact. Does not add collision damage or art.

No settings beyond `type`.

### bubble-shield

Absorb one hit and knock nearby goats away. Replenishes only on a new targeting period or reset.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `shockwaveRadius` | number, optional | 0.1 to 30 | 6.0 | Radius in meters around the shielded player that the pop shockwave reaches. |
| `shockwaveForce` | number, optional | 0 to 200 | 60.0 | Knockback force applied to a goat at the centre of the shockwave. |
| `edgeForceMultiplier` | number, optional | 0 to 1 | 0.5 | Force multiplier at the shockwave's edge. Players in between are scaled linearly toward it. |
| `minimumLaunchSpeed` | number, optional | 0 to 60 | 25.0 | Minimum horizontal launch speed in m/s for every goat the shockwave reaches. Damage scaling and defense can only push goats faster than this, so low-damage goats are still knocked clear. |
| `upwardBias` | number, optional | 0 to 1 | 0.3 | How much the shockwave pushes upward as well as outward. |

### forward-traction

Steer forward with an optional minimum throttle.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `minimumThrottle` | number, optional | 0 to 1 | 0.0 | Minimum fraction of modified movement speed, including with no input. Zero allows stopping. |

### periodic-self-damage

Apply damage to the selected goat at regular intervals.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `damagePerTick` | number, optional | 0.1 to 100 | 2.0 | Damage applied per tick. |
| `tickIntervalSeconds` | number, optional | 0.1 to 60 | 1.0 | Seconds between each damage tick. |

### collision-damage

Deal damage on body contact and optionally counter incoming charges.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the same contact-damage setting. Higher values win. |
| `enableCollisionDamageVsPlayers` | boolean, optional | - | true | Allows repeated collision contacts to damage other players while this effect is active. |
| `flatDamage` | number, optional | 0 to 100 | 6.0 | Flat damage added after speed-based damage, before this effect's multiplier. |
| `collisionDamageMultiplier` | number, optional | 0 to 5 | 1.0 | Multiplier applied to collision damage after the flat damage is added. 1 leaves it unchanged. |
| `perTargetCooldownSeconds` | number, optional | 0 to 10 | 0.25 | Minimum time before this attacker can damage the same player again through collision. |
| `counterChargeAttacks` | boolean, optional | - | true | When enabled, an incoming dash charge is cancelled and contact damage is dealt back to the attacker instead of flinging this player. |
| `chargeCounterMaxForce` | number, optional | 0 to 200 | 45.0 | Maximum incoming charge force this player can absorb. Stronger charges still fling this player, but the attacker still takes contact damage. |

### collision-knockback

Apply configured force and recoil on body contact.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the same contact-knockback setting. Higher values win. |
| `enableCollisionKnockback` | boolean, optional | - | true | Replaces normal ram force with the configured collision force while this effect is active. |
| `collisionKnockbackForce` | number, optional | 0 to 200 | 28.0 | Force applied on body contact while this effect is active. |
| `collisionKnockbackUpwardBias` | number, optional | 0 to 1 | 0.12 | Upward component added to the direction of forced collision knockback. 0 is flat; 1 is strongly upward. |
| `selfRecoilForce` | number, optional | 0 to 100 | 6.0 | Speed applied back to the attacker in the opposite direction after a forced collision hit. |
| `selfRecoilSeconds` | number, optional | 0 to 5 | 0.0 | Seconds the attacker recoils after a forced collision hit. Steering and forward movement pause during recoil. 0 keeps normal movement. |

### collision-hitstop

Change how strongly and how long body contact pauses movement.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `priority` | integer, optional | -1000 to 1000 | 0 | Priority when several effects replace the minimum hit-pause duration. Higher values win. |
| `hitstopForceMultiplier` | number, optional | 0 to 3 | 1.8 | Multiply how strongly the hit pauses movement. 1 keeps the usual strength. |
| `hitstopMinSeconds` | number, optional | 0 to 0.25 | 0.06 | Minimum movement-pause duration in seconds for hits while this effect is active. |

### charge-lock

Prevent manual charging and dashing while preserving normal movement.

No settings beyond `type`.

### visual

Show built-in art on the goat, such as chilli flames. It only changes looks.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `visualTag` | string | - | - | Built-in art shown on the goat until the effect ends. It only changes looks. |
| `removalMode` | string, optional | - | "immediate" | immediate removes art at once; release lets its departure animation finish. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

**removalMode choices**

- `immediate`: Remove the visual immediately.
- `release`: Let the visual finish its departure.

### damage

Add damage percent to the goat, or heal it.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `amount` | integer | 1 to 300 | - | Damage percent added to the goat, or removed from it when heal is enabled. |
| `heal` | boolean, optional | - | false | Remove damage instead of adding it. |

### knockback

Launch the goat away from the other goat in the trigger, or along its facing on timers and respawns.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `force` | number, optional | 0 to 400 | 160.0 | Base knockback force applied along the base direction. |
| `sidewaysAmount` | number, optional | -1 to 1 | 0.2 | How much of the base force is applied sideways (-1 left, 1 right). |
| `upwardAmount` | number, optional | 0 to 1 | 1.0 | How much of the base force is applied upward (0 none, 1 equal to base force). |
| `sidewaysRandomness` | number, optional | 0 to 1 | 0.2 | Random variation added to sidewaysAmount each hit. |
| `upwardRandomness` | number, optional | 0 to 1 | 0.0 | Random variation added to upwardAmount each hit. |
| `useCasterDirection` | boolean, optional | - | true | Push away from the goat that caused the effect. Set false to use direction. |
| `direction` | array, optional | 3 to 3 entries; each -1 to 1 | [0.0,0.0,1.0] | Custom push direction as x, y and z. |

### world-event

Start a built-in world event by name. The event is global; starting an active event restarts it.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `event` | string | a built-in world event name | - | Built-in world event to start. Starting an active event restarts its duration. |

### spawn-hazard

Spawn a named built-in hazard. It belongs to the goat that caused it: in a trigger, the other goat; on timers and at round start, the affected goat itself.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `origin` | string, optional | - | "at-target" | Where to place the hazard relative to the affected goat and the goat that caused it. |
| `spawnCount` | integer, optional | 1 to 16 | 1 | Number of hazards spawned. |
| `spawnRadius` | number, optional | 0 to 30 | 3.0 | Placement radius in meters. |
| `yOffset` | number, optional | -10 to 10 | 0.0 | Vertical spawn offset in meters. |
| `groundProbeDistance` | number, optional | 0.1 to 50 | 4.0 | How far to search downward in metres when origin is beneath-target. Ground anywhere under the goat's feet counts, including a ledge it is standing on the edge of. |

**origin choices**

- `at-target`: At the affected goat's position.
- `at-caster`: At the position of the goat that caused the effect.
- `around-target`: At random positions around the affected goat.
- `beneath-target`: On the ground beneath or near the affected goat.

### hazard-on-charge

Arm a hazard drop for the goat's next grounded dash.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `maximumArmedSeconds` | number, optional | 0 to 600 | 0.0 | Maximum time the effect stays armed in seconds. 0 keeps it armed until the next grounded dash. |
| `groundProbeDistance` | number, optional | 0.1 to 50 | 4.0 | How far below the player, in meters, to search for ground to place the hazard on. |

### hazard-on-impact

Arm a hazard spawn for a qualifying impact.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hazard` | string | a built-in hazard name | - | Built-in hazard name, such as land-mine. |
| `minimumImpactSpeed` | number, optional | 0 to 200 | 24.0 | Minimum hit force or speed needed to trigger the equipped effect. |
| `maximumArmedSeconds` | number, optional | 0 to 600 | 0.0 | Maximum time the effect stays armed. 0 keeps it armed until a qualifying impact or player death. |
| `spawnAtHitstopEnd` | boolean, optional | - | false | Wait until the affected goat's hit pause ends before spawning the hazard. Otherwise spawn it on contact. |
| `positionOffset` | array, optional | 3 to 3 entries; each -100 to 100 | [0.0,0.5,0.0] | World-space x, y and z offset in meters. |

### sticky-bomb

Equip a bomb that passes between goats and explodes when its fuse runs out.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `fuseSeconds` | number, optional | 0.1 to 60 | 10.0 | Seconds until detonation on a fresh award or when another award restarts the equipped bomb's fuse. |
| `knockbackForce` | number, optional | 0 to 400 | 80.0 | Detonation knockback force. |
| `explosionDamage` | number, optional | 0 to 300 | 25.0 | Detonation damage percent. |
| `upwardAmount` | number, optional | 0 to 3 | 0.5 | How much the explosion pushes upward as well as outward. |
| `visualTag` | string, optional | - | "sticky-bomb-fuse" | Built-in art shown on the goat carrying the bomb. |
| `transferBonusSeconds` | number, optional | 0 to 10 | 0.15 | Bonus seconds added to the fuse when the bomb passes between players, allowing for connection delay. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

### grappling-hook

Pull the closest enemy toward the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `pullSpeed` | number, optional | 0.01 to 100 | 22.0 | Pull speed in metres per second. |
| `maxDurationSeconds` | number, optional | 0.01 to 10 | 1.5 | Maximum pull duration in seconds, including time spent blocked by scenery. |
| `arrivalGap` | number, optional | 0.01 to 10 | 1.0 | Gap in metres between the two goats' bodies when the pull ends. |
| `maxRange` | number, optional | 0 to 200 | 0.0 | Furthest victim in metres from the picker. 0 means any distance. Teammates are never targeted. |

### summon-goat

Spawn a named built-in summoned goat on the goat's side.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `summonPrefab` | string | a built-in summoned goat name | - | Built-in summoned goat name, such as robo-ram. |
| `startingDamage` | number, optional | 0 to 300 | 0.0 | Starting damage percent on the summoned goat. 100 means 100%. |
| `spawnRadius` | number, optional | 0.5 to 30 | 3.0 | Maximum distance in metres from the affected goat to place the summoned goat. |
| `minimumDistance` | number, optional | 0 to 30 | 1.5 | Minimum placement distance in meters. |
| `placementAttempts` | integer, optional | 1 to 64 | 12 | Maximum arena placement attempts. |
| `surfaceOffset` | number, optional | 0 to 10 | 0.5 | Height above the sampled surface in meters. |

### bear-trap

Lock movement until Charge presses or the timer release the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `hintLabel` | string, optional | up to 4096 characters | "Trapped!" | Prompt shown above the stuck player. |
| `hitsToBreak` | integer, optional | 1 to 100 | 5 | Charge presses required to break free. |
| `maxDurationSeconds` | number, optional | 0 to 60 | 10.0 | Maximum time the target remains stuck before escaping automatically (seconds). |
| `trappedTurnSpeedMultiplier` | number, optional | 0 to 1 | 0.25 | Turn speed multiplier while trapped. Lower values make aiming out of the trap slower. |
| `botMashIntervalSeconds` | array, optional | 2 to 2 entries; each 0.01 to 10 | [0.14,0.32] | Bot press intervals in seconds at maximum and minimum skill. |

### death-save

Prevent one death and return the goat to the arena.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `visualTag` | string, optional | - | "death-save-balloon" | Built-in art shown on the goat while its death save is ready. |
| `holdingLifetimeSeconds` | number, optional | 0.05 to 600 | 20.0 | Seconds the unused death save remains equipped. Once elapsed, it expires the next time the player is grounded. |
| `recoveryInvincibilitySeconds` | number, optional | 0 to 30 | 3.0 | Seconds of invincibility after landing. The goat cannot be hit during the lift or drop. |
| `recoveryFloatSpeed` | number, optional | 0.1 to 100 | 16.0 | Average lift speed in meters per second along the balloon's path: straight up from the knockout, then across to the spawn. Knockouts further away take longer to carry back. |
| `recoveryMinFloatSeconds` | number, optional | 0.05 to 10 | 1.2 | Shortest lift in seconds, so knockouts right beside the spawn still read as a rescue. |
| `recoveryFloatArcHeight` | number, optional | 0 to 30 | 1.5 | Extra vertical arc in meters while rising to the release point. |
| `recoveryReleaseY` | number, optional | -10000 to 10000 | 30.0 | Height on the map's vertical Y axis where the balloon releases the goat above its return point. |
| `recoveryFloatEase` | string, optional | - | "in-out-sine" | How the rescue flight speeds up or slows down. |

**visualTag choices**

- `chilli`: Chilli flames.
- `syringe-speed`: Speed syringe visual.
- `death-save-balloon`: Balloon visual only; does not prevent death.
- `sticky-bomb-fuse`: Bomb fuse visual only; does not create a bomb.
- `tin-can`: Tin can visual.
- `spike-ball`: Spike ball visual only; use spiked or collision effects for gameplay.
- `magnet`: Magnet visual only.
- `fireworks`: Firework rocket visual only.
- `bear-trap`: Bear trap visual only; does not lock movement.
- `bubble-shield`: Bubble visual only; does not absorb hits.
- `wings`: Wings visual only; use wings for gameplay.
- `black-hole`: Crackling black hole energy visual only; does not create a black hole.
- `land-mine`: Land mine towed behind the goat, visual only; does not drop a mine.
- `golden-horns`: Golden sparkles visual only; does not change damage.
- `dizzy-stars`: Dizzy stars circling the goat's head, visual only; does not scramble steering.

**recoveryFloatEase choices**

- `linear`: Constant speed.
- `in-sine`: Accelerate smoothly.
- `out-sine`: Decelerate smoothly.
- `in-out-sine`: Accelerate and decelerate smoothly.

### magnet-pull

Turn other goats toward the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `attractionDelaySeconds` | number, optional | 0 to 5 | 0.35 | Delay in seconds before players begin turning toward the picker. |
| `rotateTowardPickerSeconds` | number, optional | 0 to 5 | 0.55 | Seconds to turn toward the picker in the player's gravity plane. Use 0 for an instant snap. |
| `holdFacingSeconds` | number, optional | 0 to 5 | 0.25 | How long players remain forced to face the picker after the turn completes. |

### movement-lock

Lock movement until hits or the timer release the goat.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `maxDurationSeconds` | number, optional | 0.5 to 60 | 10.0 | Maximum duration before the lock expires automatically. |
| `hitsToBreak` | integer, optional | 0 to 100 | 10 | Number of knockback hits required to break free. 0 means only the timer releases the goat. |

### delayed-knockback

Launch the goat after a delay.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `delaySeconds` | number, optional | 0 to 30 | 2.0 | Seconds before the knockback fires. |
| `force` | number, optional | 0 to 400 | 80.0 | How hard the goat is launched. |
| `useCasterDirection` | boolean, optional | - | true | If true, launch away from the goat that caused the effect. |
| `upwardAmount` | number, optional | 0 to 1 | 0.3 | How much the launch points upward. 0 is flat; 1 launches at about 45 degrees. |

### snowball

Roll as a giant snowball that shrinks as you roll, get hit and melt. While big, the goat takes less knockback and knocks away goats it rolls into. The effects inside last until the snow runs out.

| Field | Type | Range or length | Default | Meaning |
| --- | --- | --- | --- | --- |
| `fullSize` | number, optional | 1 to 3 | 1.6 | Size multiplier with a full snowball. It shrinks toward emptySize as the snow runs out. |
| `emptySize` | number, optional | 0.5 to 3 | 1.0 | Size multiplier just before the last snow runs out. The goat then returns to normal size. |
| `rollDistance` | number, optional | 1 to 1000 | 150.0 | Meters of rolling along the ground that wear away a full snowball on their own. |
| `meltSeconds` | number, optional | 1 to 600 | 30.0 | Seconds a full snowball takes to melt on its own, even when standing still. |
| `damageToBreak` | number, optional | 1 to 500 | 60.0 | Damage percent taken while rolling that knocks away a full snowball's snow on its own. |
| `rollAcceleration` | number, optional | 0 to 200 | 20.0 | Speed the snowball gains per second while you steer. Lower feels heavier. |
| `rollFriction` | number, optional | 0 to 200 | 6.0 | Speed the snowball loses per second when you let go. Lower keeps it rolling longer. |
| `rollSpeed` | number, optional | 0.25 to 3 | 1.15 | Top rolling speed compared with the goat's normal top speed. |
| `downhillPull` | number, optional | 0 to 1 | 0.6 | How strongly slopes pull the snowball downhill. 0 ignores slopes. |
| `fullKnockbackTaken` | number, optional | 0 to 1 | 0.3 | Knockback taken with a full snowball. It returns toward normal (1) as the snowball shrinks. |
| `fullContactForce` | number, optional | 0 to 200 | 45.0 | Force applied to goats you roll into with a full snowball. |
| `emptyContactForce` | number, optional | 0 to 200 | 20.0 | Force applied to goats you roll into just before the snow runs out. |
| `contactUpwardBias` | number, optional | 0 to 1 | 0.15 | How much rolling into a goat pushes it upward as well as away. 0 is flat. |
| `contactSpeedKept` | number, optional | 0 to 1 | 0.85 | Share of its speed the snowball keeps each time it rolls into a goat. It never bounces back; after a brief impact hitstop it keeps rolling through. |
| `effects` | array, optional | 0 to 32 entries | - | Effects that last until the snow runs out, such as charge-lock or collision-damage. |

## Built-in content names

Items and world events have stable lowercase-hyphen pack names. They stay the same if an in-game name changes.

**item names**

- `balloon`: Balloon
- `black-hole`: Black Hole
- `boomerang`: Boomerang
- `chilli`: Chilli
- `golden-horns`: Golden Horns
- `hotdog`: Hotdog
- `magnifying-glass`: Magnifying Glass
- `meteor-shower`: Meteor Shower
- `mushroom`: Mushroom
- `spike-ball`: Spike Ball
- `sticky-bomb`: Sticky Bomb
- `bear-trap`: Bear Trap
- `syringe`: Syringe
- `fireworks`: Fireworks
- `magnet`: Magnet
- `tin-can`: Tin Can
- `bubble-shield`: Bubble Shield
- `land-mine`: Land Mine
- `jump-pad`: Jump Pad
- `sawblade`: Sawblade
- `robo-ram`: Robo Ram
- `paintbrush`: Paintbrush
- `grappling-hook`: Grappling Hook
- `fan`: Fan
- `tornado`: Tornado
- `wings`: Wings
- `jukebox`: Jukebox
- `portal`: Portal
- `snowflake`: Snowflake
- `eggnog`: Eggnog
- `santas-sleigh`: Santa's Sleigh
- `snowball`: Snowball
- `snowman`: Snowman

**world event names**

- `low-gravity`: Low Gravity
- `meteor-shower`: Meteor Shower
- `stalactites`: Stalactites
- `paintbrush`: Paintbrush
- `tornado`: Tornado
- `blizzard`: Blizzard
- `jukebox`: Jukebox
- `santas-sleigh`: Santa's Sleigh

**hazard names**

- `black-hole`: black-hole
- `boomerang`: boomerang
- `land-mine`: land-mine
- `jump-pad`: jump-pad
- `sawblade`: sawblade
- `fan`: fan
- `portal`: portal
- `snowman`: snowman

**summoned goat names**

- `robo-ram`: robo-ram

## Cross-field constraints and limits

- Use extends with a built-in pack name to write only overrides. Without extends, round, tieBreak, rules, and either lives or score plus negativeScores are required. Rule settings omitted from a new rule use the defaults below. Nested array entries still require their documented fields.
- player-effects needs at least one target. Each target lists at least one effect that lasts while a goat matches the target. Effects that act once or end on their own cannot go here. Each effect type may appear only once per target.
- trigger-effects item accepts a built-in item name, local:<folder>, workshop:<file-id> or random. Custom items named this way are shared with everyone, including later joiners, and count toward the 32-item and 48 KiB limits. A published mode uploads local: items under their Workshop IDs, so publish those items first. trigger-effects needs at least one trigger. Each trigger needs at least one trigger effect or an item. Triggers fire only during play.
- player-effects target keys and trigger-effects every and onRoundStart targets share these rules: role-holder requires rotating-role, hill-holder requires hill-control, and bell-carrier requires oddbell. score-leaders and last-place include all tied individuals but select nobody when every eligible contestant has the same score.
- Rules are keyed by type, so each type appears once. Inherited settings merge by field. Arrays replace the whole base array. Null removes an inherited rule. Endless respawns require at least one rule.
- lives implies limited respawns, the lives unit and a zero score floor. It forbids score and negativeScores and allows only non-scoring rules (player-effects, trigger-effects, rotating-role, charged-hit-grants-item). Set lives to null plus score and negativeScores to switch an inherited lives mode to endless respawns.
- tieBreak is either sudden-death, which uses the game's usual sudden death, or an object with overtimeSeconds. Switching between these forms replaces the tie-break choice.
- bell-battle startBellCount must not exceed maxLooseBells.
- The folder name supplies the local identity; manifests have no id field. Names and rule keys are case-sensitive. Write choices exactly as listed, in lowercase with hyphens, including targets and visual tags. Unknown fields, duplicate keys and numbers in place of named choices are rejected.
- Text allows at most 4096 source characters. Rich-text tags and control characters are stripped from player-visible text, which is trimmed and capped at its documented length.
- Game-mode and item manifests are limited to 16 KiB of UTF-8 JSON and nesting depth 16. A game mode can have at most ten rules. A session can tick at most eight custom modes, and their complete definitions must fit within 48 KiB together. Numbers must be finite. Session round-time and starting-lives settings may override pack values.
- Packs use the game's existing art, sounds and match item pool. Choose built-in items, hazards, summoned goats and world events by the names listed below. Item packs can add a model and pickupSound. Other players see and hear custom item files only through Workshop; unavailable files use presentation or nothing. Game-mode packs use built-in art and sounds. Custom scripts are unavailable. An item unavailable in the current build is reported in the log and not granted. Hill and bell modes need maps with hill routes and safe ground.
