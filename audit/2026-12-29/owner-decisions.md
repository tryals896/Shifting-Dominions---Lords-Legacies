# Decisions for the owner

[Back to the decisions](README.md). Every row and its evidence is in [findings-owner.csv](findings-owner.csv). Nothing here is a fault: each is covered by a plan or an earlier decision. The question is whether that still holds.

## OWNER-1

**Do the planned features stay in the code before they are connected?** 179 findings, 4,798 lines. **Suggestion:** keep them.

They are tested rules for features in the design documents, such as commanders, depots, perks and detachments. Only tests call them today. Keeping them costs reading time and upkeep; deleting them throws away finished work.

- **The weakest case:** [`BattleAI/src/Rules/Commitment.cs:1`](<../../BattleAI/src/Rules/Commitment.cs#L1>), 86 lines. Newer rules now decide when a man strikes, so this file may never be needed.
- **One plan built twice:** camp sickness is modelled in both the Campaign manager and Aftermath (`campaign-aftermath-048`). Pick one before either is connected.

| Module | Findings | Lines |
|---|--:|--:|
| Units | 26 | 1062 |
| BattleAI | 16 | 859 |
| RegionMovement | 43 | 754 |
| Gear | 21 | 555 |
| Skills | 19 | 497 |
| AutoResolve | 10 | 382 |
| CampaignManager | 8 | 233 |
| Damage | 6 | 163 |
| Aftermath | 6 | 153 |
| Contracts | 10 | 94 |
| Combat | 9 | 41 |
| Technology | 5 | 5 |

<details>
<summary>The 25 largest</summary>

| Lines | Id | Where | What | Where it is planned |
|--:|---|---|---|---|
| 343 | `battleai-1-036` | [`BattleAI/src/Rules/Conduct.cs:1`](<../../BattleAI/src/Rules/Conduct.cs#L1>) | Captain mode, not connected | BattleAI/AGENTS.md: 'Commander's plans, morale and volleys stay disconnected until they say so'; DESIGN 4.2 |
| 298 | `battleai-1-035` | [`BattleAI/src/Rules/Commander.cs:1`](<../../BattleAI/src/Rules/Commander.cs#L1>) | Plans, phases and direct orders, not connected | BattleAI/AGENTS.md: 'Commander's plans, morale and volleys stay disconnected until they say so'; DESIGN 4.3, 4.4 |
| 202 | `units-1-029` | [`Units/src/Depots.cs:101`](<../../Units/src/Depots.cs#L101>) | DepotStore is never created outside the tests | OPTIONS.md:35,302: 'Settled: generally depots, none in the field'; AGENTS.md next tasks 'Join depots to the game' |
| 178 | `units-1-027` | [`Units/src/Advancement.cs:1`](<../../Units/src/Advancement.cs#L1>) | Whole file reached only by tests | DESIGN.md §6 'Built as logic, not joined to the game'; AGENTS.md:9; planned successor of RiseOf (Advancement.cs:124); P2, P5 undecided |
| 176 | `skills-troop-023` | [`Skills/src/Rules/Perks.cs:1`](<../../Skills/src/Rules/Perks.cs#L1>) | Perk plan: no production reader | DESIGN sections 7-8, steps 5-6; Skills/check |
| 174 | `units-1-036` | [`Units/src/FollowerLogic.cs:44`](<../../Units/src/FollowerLogic.cs#L44>) | Follower events and favours reached only by tests | DESIGN.md §3; C4, C5 undecided; AGENTS.md next tasks (save FollowerBook in SyncData) |
| 167 | `units-1-031` | [`Units/src/Recruiting.cs:1`](<../../Units/src/Recruiting.cs#L1>) | Whole file reached only by tests | DESIGN.md §4 'Built as logic, not joined to the game'; F1 not answered (OPTIONS.md:53); AGENTS.md next tasks |
| 130 | `autoresolve-contracts-014` | [`AutoResolve/src/Rules/SpecialBattles.cs:15`](<../../AutoResolve/src/Rules/SpecialBattles.cs#L15>) | Siege, raid and sea models: tests only | DESIGN.md:146-152 ('first rules built, off'), option 8.10, step 7 |
| 106 | `gear-2-026` | [`Gear/src/Rules/Stock.cs:152`](<../../Gear/src/Rules/Stock.cs#L152>) | Split, Join, TryEquip, CanEquip, Copy, Settle: tests only | DESIGN.md 8 (IUnitArms, 'How our rules serve it'); AGENTS.md next tasks 'publish IUnitArms on Stock.CanEquip and TryEquip', Split and Join for MenMoved |
| 104 | `skills-troop-021` | [`Skills/src/Rules/Fighter.cs:1`](<../../Skills/src/Rules/Fighter.cs#L1>) | Fighter, Moment, When, HitKind: reached only by tests | Contracts.cs IFighterSkills, Combat bridge, DESIGN section 14 steps 4-6 |
| 90 | `skills-troop-022` | [`Skills/src/Rules/Effects.cs:1`](<../../Skills/src/Rules/Effects.cs#L1>) | Effects table: reached only by Perks.cs, Fighter.cs and tests | Contracts.cs SkillEffect, DESIGN section 10, AGENTS.md 'What must stay true' |
| 89 | `map-2-051` | [`RegionMovement/src/Rules/Detachments.cs:45`](<../../RegionMovement/src/Rules/Detachments.cs#L45>) | DetachmentRules (Send, Step, WayHours, Clash) | planned rules in root DESIGN.md sections 5-6; owner decides |
| 88 | `battleai-1-034` | [`BattleAI/src/Rules/BattleUnit.cs:1`](<../../BattleAI/src/Rules/BattleUnit.cs#L1>) | Units worked out from soldiers, not connected | BattleAI/AGENTS.md: 'Commander's plans, morale and volleys stay disconnected until they say so'; DESIGN 11 step 1 |
| 86 | `battleai-1-037` | [`BattleAI/src/Rules/Commitment.cs:1`](<../../BattleAI/src/Rules/Commitment.cs#L1>) | Choosing and punishing attacks: no rule, simulation or game path uses it | BattleAI/AGENTS.md table 'Attacks, punishing a miss / Commitment.cs'; DESIGN 4.7 |
| 83 | `autoresolve-contracts-013` | [`AutoResolve/src/Rules/HitPlan.cs:12`](<../../AutoResolve/src/Rules/HitPlan.cs#L12>) | HitPlan: tests only | DESIGN.md:51-56 and build order step 2 (221). Keep unless the plan changes |
| 83 | `campaign-aftermath-024` | [`CampaignManager/src/Rules/Sickness.cs:1`](<../../CampaignManager/src/Rules/Sickness.cs#L1>) | CampCourse and EpidemicCourse: tests and toy campaign only | DESIGN.md:357, :361 (build steps 4 and 8), :376 |
| 82 | `units-1-028` | [`Units/src/Depots.cs:9`](<../../Units/src/Depots.cs#L9>) | Place, Detachment, DepotOffer: only the unused depot logic and tests | OPTIONS.md:35 and 302: owner settled R1 on depots, so this is wanted work |
| 80 | `gear-2-018` | [`Gear/src/Rules/Smithing.cs:1`](<../../Gear/src/Rules/Smithing.cs#L1>) | Whole Smithing rule file: tests only | Gear/AGENTS.md next tasks ('Connect stocks, refills, loot and smithing') and DESIGN.md 11 steps 7-10, 15, 16: rules done, connection planned, owner chooses |
| 67 | `map-1-041` | [`RegionMovement/bridge-check/Program.cs:1`](<../../RegionMovement/bridge-check/Program.cs#L1>) | Check of the unused bridge | planned staged battles; MODULES.md:162, AutoResolve reader; owner decides |
| 64 | `autoresolve-contracts-011` | [`AutoResolve/src/Rules/UnitLosses.cs:1`](<../../AutoResolve/src/Rules/UnitLosses.cs#L1>) | UnitLosses.Share: tests only, and Units already deals the losses itself | DESIGN.md:49 and :69 ('our own dealing of dead and wounded'), build step 4; ask Auto-resolve's owner to choose Units' dealing or this one |
| 64 | `gear-2-008` | [`Gear/src/Rules/Condition.cs:1`](<../../Gear/src/Rules/Condition.cs#L1>) | Weapon wear state machine: only tests call it | Gear/AGENTS.md: weapon wear is on hold by the owner, 'Keep that code and its tests, but don't connect or extend them until the owner says so' |
| 63 | `campaign-aftermath-028` | [`Aftermath/src/Rules/AftermathSave.cs:1`](<../../Aftermath/src/Rules/AftermathSave.cs#L1>) | AftermathSave: tests only | Aftermath/DESIGN.md:84 (save data as plain strings), AGENTS.md:7, :23 |
| 63 | `damage-src-1-013` | [`Damage/src/Game/HitsNeeded.cs:10`](<../../Damage/src/Game/HitsNeeded.cs#L10>) | HitsNeeded: no module asks | planned consumers of IHitsNeeded |
| 56 | `campaign-aftermath-025` | [`CampaignManager/src/Rules/HistoryStore.cs:1`](<../../CampaignManager/src/Rules/HistoryStore.cs#L1>) | HistoryStore: tests only | DESIGN.md:284 and AGENTS.md:100: a bridge publishes HistoryStore as ICampaignHistory |
| 52 | `map-2-056` | [`RegionMovement/src/Rules/StagedBattle.cs:254`](<../../RegionMovement/src/Rules/StagedBattle.cs#L254>) | StageRules | planned rules in root DESIGN.md sections 5-6; owner decides |

</details>

## OWNER-2

**Which old versions and switches may go?** 90 findings, 581 lines. **Suggestion:** remove the older guard, keep the rest until you have played with the choice.

- **The older guard** (`Choices.Block = BlockBy.Game`) and what serves only it: about 169 lines in 22 findings. You replaced it with our own block on 2026-12-26 (`Combat/DESIGN.md:134`) and it stays as a way back. Most of Combat's check still runs under it, so the block that ships gets less testing (`combat-tests-1-022` in BUG-5).
- **The conversion tool** (`tools/conversion`, 76 lines): the list in `Gear/list` covers the same ground, but Damage's guide still tells agents to run it.
- The others are single switches with a documented alternative.

<details>
<summary>All 90</summary>

| Lines | Id | Where | What | Why it is still there |
|--:|---|---|---|---|
| 62 | `assets-tools-062` | [`tools/conversion/Main.cs:1`](<../../tools/conversion/Main.cs#L1>) | Weapon table tool overtaken by Gear/list | Damage/AGENTS.md:145 tells agents to run it after changing a rule signature; HANDOFFS.md:379 documents the command; Gear/DESIGN.md:361 uses it as the cross-check |
| 45 | `combat-tests-1-021` | [`Combat/check/Program.cs:575`](<../../Combat/check/Program.cs#L575>) | GuardTurning checks the game-block path only | Combat/DESIGN.md:134; Features.cs:62 OwnBlock is off when the setting is Game |
| 35 | `technology-019` | [`Technology/src/Rules/Workshops.cs:1`](<../../Technology/src/Rules/Workshops.cs#L1>) | Older workshop rules kept beside WorkshopTrade.cs | Technology/AGENTS.md:24 keeps it on purpose 'for the game's own production lines'; DESIGN.md:337 lists it, DESIGN.md:238 plans to skip the game's lines a town can't make |
| 31 | `gear-1-016` | [`Gear/list/Fixes.cs:42`](<../../Gear/list/Fixes.cs#L42>) | Sections 1 and 2 of fixes.md: before/after of Damage 0.3.0 | Same documented --fixes output as gear-1-015 |
| 24 | `map-1-028` | [`RegionMovement/src/BlockPrompt.cs:125`](<../../RegionMovement/src/BlockPrompt.cs#L125>) | Second "What do you do?" dialog for several actions, while only one exists | second action (ambush/attack/harass), DESIGN.md:454-455 |
| 19 | `gear-1-015` | [`Gear/list/Fixes.cs:13`](<../../Gear/list/Fixes.cs#L13>) | Before(): Damage's numbers from before 0.3.0 | Gear/DESIGN.md 13 'the list undoes them in memory to show before and after'; Gear/AGENTS.md documents --fixes 'To see the three corrections in Damage ... before and … |
| 18 | `assets-tools-013` | [`Assets/U7-grapple/build.mjs:33`](<../../Assets/U7-grapple/build.mjs#L33>) | Half of the build script exists only for the browser mock-up | As index.html: owner review pending, ASSETS.md:323 |
| 14 | `assets-tools-063` | [`tools/conversion/Conversion.csproj:1`](<../../tools/conversion/Conversion.csproj#L1>) | Project of the overtaken weapon table tool | as assets-tools-062 |
| 12 | `combat-tests-2-024` | [`Combat/tests/Program.cs:707`](<../../Combat/tests/Program.cs#L707>) | Tests how long a chosen side holds before the guard turns by itself again | Combat/DESIGN.md:134 |
| 12 | `damage-tests-2-012` | [`Damage/tests/Program.cs:270`](<../../Damage/tests/Program.cs#L270>) | Gear() runs under the superseded 0.19 tuning, not the shipped one | Damage/DESIGN.md:341 |
| 11 | `battleai-1-015` | [`BattleAI/bridge/Bridge.cs:147`](<../../BattleAI/bridge/Bridge.cs#L147>) | Intents.Set and its statics serve only the old guard hint | as battleai-1-013 |
| 11 | `combat-game-3-023` | [`Combat/src/PlayerControls.cs:536`](<../../Combat/src/PlayerControls.cs#L536>) | Two alternative ways of looking kept as prototype trials | DESIGN.md:17 'The prototype has all three ways on a test key'; DESIGN.md:597 F10 table row |
| 11 | `combat-game-4-006` | [`Combat/src/QuickStep.cs:81`](<../../Combat/src/QuickStep.cs#L81>) | Second quick-step method (placing) that no setting ever selects | DESIGN.md:560 'The quick step is the pushed one; Choices.StepPlaced is the other'; Choices.cs:294 UNDECIDED |
| 10 | `combat-game-2-010` | [`Combat/src/GuardDirection.cs:186`](<../../Combat/src/GuardDirection.cs#L186>) | Older automatic guard: Harmony postfix that answers for the locked enemy | DESIGN.md:134 "Choices.Block = BlockBy.Game brings the older way back. Never run in the game"; Combat/check/Program.cs:42,100-104 TheOlderWay exercises it; … |
| 10 | `combat-rules-1-033` | [`Combat/src/Rules/Choices.cs:46`](<../../Combat/src/Rules/Choices.cs#L46>) | GuardTurns: two of three values belong to the replaced block | DESIGN.md:134 and Choices.cs:96-103: BlockBy.Game brings the older way back in one step |
| 10 | `combat-rules-1-018` | [`Combat/src/Rules/Grapple.cs:540`](<../../Combat/src/Rules/Grapple.cs#L540>) | HeldSoldier.StartingBreath: only for a hold after stamina was switched off by errors | DESIGN.md:965 documents the breath a soldier gets in a hold when exhaustion is off |
| 9 | `autoresolve-contracts-026` | [`AutoResolve/src/Rules/Inputs.cs:35`](<../../AutoResolve/src/Rules/Inputs.cs#L35>) | LuckyHit option: built, always off | DESIGN.md:93 and OPTIONS.md open option 1: 'built, off', undecided |
| 9 | `combat-tests-1-020` | [`Combat/check/Program.cs:98`](<../../Combat/check/Program.cs#L98>) | Checks run under settings nobody ships | Combat/DESIGN.md:134 'Choices.Block = BlockBy.Game brings the older way back' |
| 9 | `combat-game-2-011` | [`Combat/src/GuardDirection.cs:31`](<../../Combat/src/GuardDirection.cs#L31>) | Older automatic guard: the two patches for the postfix | DESIGN.md:134 "Choices.Block = BlockBy.Game brings the older way back. Never run in the game"; Combat/check/Program.cs:42,100-104 TheOlderWay exercises it; DESIGN.md:513 |
| 9 | `combat-rules-2-011` | [`Combat/src/Rules/Soldiers.cs:5`](<../../Combat/src/Rules/Soldiers.cs#L5>) | SoldierParry enum: the value Game is never chosen | DESIGN.md:463: Choices.Parries brings back the engine's parries; Choices.cs:81 UNDECIDED |
| 9 | `damage-src-1-018` | [`Damage/src/Game/HitInput.cs:169`](<../../Damage/src/Game/HitInput.cs#L169>) | SpotShare only for the switched-off wind-up rule | Tuning.GameWindUpForce choice |
| 9 | `technology-020` | [`Technology/tests/Program.cs:123`](<../../Technology/tests/Program.cs#L123>) | Tests of the older workshop rules | as technology-019 |
| 8 | `combat-rules-2-010` | [`Combat/src/Rules/GuardTurn.cs:61`](<../../Combat/src/Rules/GuardTurn.cs#L61>) | The guard that turns by itself (See -> Go(Against)) cannot run in production | DESIGN.md:134 and Choices.cs:96-103: BlockBy.Game brings the older way back; check/Program.cs:98: It still has to work |
| 8 | `damage-src-2-001` | [`Damage/src/Rules/Tuning.cs:271`](<../../Damage/src/Rules/Tuning.cs#L271>) | OldWear switch and its tables: the superseded wear rule kept beside the new one | documented fallback, DESIGN.md:62 |
| 7 | `autoresolve-contracts-023` | [`AutoResolve/src/Rules/FieldBattle.cs:151`](<../../AutoResolve/src/Rules/FieldBattle.cs#L151>) | Leaving after the skirmish: branch never taken | DESIGN.md:41, 118-120; OPTIONS.md:366 |
| 7 | `combat-game-2-008` | [`Combat/src/GuardDirection.cs:163`](<../../Combat/src/GuardDirection.cs#L163>) | Older automatic guard: putting the game option back | DESIGN.md:134 "Choices.Block = BlockBy.Game brings the older way back. Never run in the game"; Combat/check/Program.cs:42,100-104 TheOlderWay exercises it |
| 7 | `combat-tests-2-023` | [`Combat/tests/Program.cs:698`](<../../Combat/tests/Program.cs#L698>) | Tests the guard that turns by itself, which the user replaced | Combat/DESIGN.md:134 and 694 |
| 6 | `combat-game-2-009` | [`Combat/src/GuardDirection.cs:176`](<../../Combat/src/GuardDirection.cs#L176>) | Older automatic guard: waiting ten ticks for the game to ask | DESIGN.md:134 "Choices.Block = BlockBy.Game brings the older way back. Never run in the game"; Combat/check/Program.cs:42,100-104 TheOlderWay exercises it |
| 6 | `combat-rules-1-021` | [`Combat/src/Rules/Choices.cs:72`](<../../Combat/src/Rules/Choices.cs#L72>) | HoldEndsWhenEmpty keeps a rule the user has decided against | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 6 | `combat-rules-1-022` | [`Combat/src/Rules/Grapple.cs:423`](<../../Combat/src/Rules/Grapple.cs#L423>) | RanOut serves only the switched-off older rule | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 6 | `combat-rules-2-008` | [`Combat/src/Rules/GuardTurn.cs:49`](<../../Combat/src/Rules/GuardTurn.cs#L49>) | KeepChoice and its timer matter only with Choices.Guard = ByItselfOrPlayer, which nothing sets | DESIGN.md:134 and Choices.cs:96-103: BlockBy.Game brings the older way back; check/Program.cs:98: It still has to work |
| 6 | `combat-rules-2-009` | [`Combat/src/Rules/GuardTurn.cs:94`](<../../Combat/src/Rules/GuardTurn.cs#L94>) | Keep() is only `return GuardChoice.Moved` once the unused guard modes are gone | DESIGN.md:134 and Choices.cs:96-103: BlockBy.Game brings the older way back; check/Program.cs:98: It still has to work |
| 6 | `autoresolve-contracts-031` | [`Contracts/Contracts.cs:1022`](<../../Contracts/Contracts.cs#L1022>) | CampaignLog first draft: Reported and the three-text Report | Manager: append-only library (Contracts.csproj:5, MODULES.md:176) |
| 6 | `damage-src-1-019` | [`Damage/src/Game/HitInput.cs:127`](<../../Damage/src/Game/HitInput.cs#L127>) | Wind-up removal never runs | Tuning.GameWindUpForce choice |
| 5 | `combat-game-2-007` | [`Combat/src/GuardDirection.cs:97`](<../../Combat/src/GuardDirection.cs#L97>) | Older automatic guard: switching the game option on | DESIGN.md:134 "Choices.Block = BlockBy.Game brings the older way back. Never run in the game"; Combat/check/Program.cs:42,100-104 TheOlderWay exercises it |
| 5 | `combat-tests-2-022` | [`Combat/tests/GrappleTests.cs:236`](<../../Combat/tests/GrappleTests.cs#L236>) | Tests of the superseded "hold ends when out of breath" rule | Combat/DESIGN.md:915 older rule kept as a setting; Choices.cs:72-76 |
| 5 | `damage-src-2-002` | [`Damage/src/Rules/ArmourWear.cs:51`](<../../Damage/src/Rules/ArmourWear.cs#L51>) | OldWear branch in ArmourWear.From | Tuning.OldWear |
| 4 | `battleai-1-019` | [`BattleAI/bridge/Bridge.cs:47`](<../../BattleAI/bridge/Bridge.cs#L47>) | Down() by IInjuries serves only Damage before IFallen | DESIGN 4.10 'Who is down ... IInjuries, otherwise the fall animation'; AGENTS 'the installed contracts library may be older and lack one' |
| 4 | `battleai-1-017` | [`BattleAI/src/Game/CarefulSoldiers.cs:41`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L41>) | Own bookkeeping of parries for a Combat before 0.16.5 | DESIGN 4.10 'with an older Combat a parry counts for 0.9 s' |
| 4 | `battleai-1-011` | [`BattleAI/src/Rules/Choices.cs:22`](<../../BattleAI/src/Rules/Choices.cs#L22>) | SpacingInCharge is only varied by one test | DESIGN 4.10 settings table and section 10 '(built, SpacingInCharge) Settled' |
| 4 | `damage-tests-1-024` | [`Damage/check/RealCombat.cs:184`](<../../Damage/check/RealCombat.cs#L184>) | Condition for Combat before 0.16.2 | Damage/AGENTS.md:84 (support matrix) |
| 3 | `combat-game-1-020` | [`Combat/src/Committing.cs:563`](<../../Combat/src/Committing.cs#L563>) | WindUp serves only the older held-swing mode | DESIGN.md:717 "Off with Choices.SwingsGo": documented off switch |
| 3 | `combat-game-1-021` | [`Combat/src/Committing.cs:647`](<../../Combat/src/Committing.cs#L647>) | Input branches for SwingsGo=false | DESIGN.md:717 documented off switch |
| 3 | `combat-rules-1-017` | [`Combat/src/Rules/Breath.cs:15`](<../../Combat/src/Rules/Breath.cs#L15>) | Pace.Of belongs to the older breath that only runs after the stamina part has failed | DESIGN.md:965 documents the breath a soldier gets in a hold when exhaustion is off; Exertion summary: with exhaustion off only the player has breath |
| 3 | `combat-rules-1-020` | [`Combat/src/Rules/Choices.cs:69`](<../../Combat/src/Rules/Choices.cs#L69>) | Choices.Wounds can change nothing while stamina is on | DESIGN.md:965 UNDECIDED: Choices.Wounds |
| 3 | `combat-tests-2-025` | [`Combat/tests/Program.cs:729`](<../../Combat/tests/Program.cs#L729>) | Tests GuardTurns.ByItself, which nothing ever selects | Choices.cs:102 'The others count only with BlockBy.Game', the way back in Combat/DESIGN.md:134 |
| 3 | `damage-src-1-021` | [`Damage/src/Game/HitLog.cs:58`](<../../Damage/src/Game/HitLog.cs#L58>) | HitLog.Whole feeds only the switched-off wind-up rule | Tuning.GameWindUpForce choice |
| 3 | `damage-src-2-003` | [`Damage/src/Rules/Armour.cs:69`](<../../Damage/src/Rules/Armour.cs#L69>) | ArmourPiece.Outside exists only for the OldWear branch | Tuning.OldWear |
| 3 | `damage-tests-2-014` | [`Damage/tests/Program.cs:357`](<../../Damage/tests/Program.cs#L357>) | Test of the retired OldWear rule | Damage/DESIGN.md:62 |
| 2 | `autoresolve-contracts-022` | [`AutoResolve/src/Rules/FieldBattle.cs:26`](<../../AutoResolve/src/Rules/FieldBattle.cs#L26>) | Leaving after the skirmish: options nobody can set | DESIGN.md:41, 118-120 and OPTIONS.md:366: open option 7, 'only where Map says so' |
| 2 | `battleai-1-014` | [`BattleAI/bridge/Bridge.cs:24`](<../../BattleAI/bridge/Bridge.cs#L24>) | Bridge wiring of the old guard hint | as battleai-1-013 |
| 2 | `battleai-1-010` | [`BattleAI/src/Game/CarefulSoldiers.cs:75`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L75>) | Other tests a constant | DESIGN 4.10 'One setting, CareInChargeDecided: always, only below 40 men, or never' |
| 2 | `battleai-1-018` | [`BattleAI/src/Game/CarefulSoldiers.cs:237`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L237>) | Writers of the old parry bookkeeping | as battleai-1-017 |
| 2 | `battleai-1-013` | [`BattleAI/src/Game/Combat.cs:23`](<../../BattleAI/src/Game/Combat.cs#L23>) | Combat.Guard only serves Combat 0.14 to 0.15 | DESIGN 4.10 'Without IFocus the old hint is used'; HANDOFFS:215 'falls back to the old hints with 0.15.1' |
| 2 | `battleai-2-020` | [`BattleAI/src/Rules/Distance.cs:65`](<../../BattleAI/src/Rules/Distance.cs#L65>) | Facing.Fearless: a trait nobody has | DESIGN 534 'Trait for later: Facing.Fearless', after the user's 'some unit types that can bypass this as a special trait later' |
| 2 | `battleai-2-018` | [`BattleAI/src/Rules/PairingTuning.cs:9`](<../../BattleAI/src/Rules/PairingTuning.cs#L9>) | HelpsFriends switch for a question the owner already settled | DESIGN 4.10 Pairing, the user: 'Our default should be ... help their ally'; the owner settled the value, not that the switch may go |
| 2 | `battleai-2-017` | [`BattleAI/src/Rules/Tuning.cs:144`](<../../BattleAI/src/Rules/Tuning.cs#L144>) | MindsHisStep is a const switch that is always true | DESIGN 383 'Our assumption ... MindsHisStep turns that off', undecided |
| 2 | `combat-rules-1-032` | [`Combat/src/Rules/Choices.cs:306`](<../../Combat/src/Rules/Choices.cs#L306>) | StrikeHeldPlayer is never varied, not even in a test | Choices.cs:306 UNDECIDED; DESIGN.md:917 says whether two at most applies to the player is the user's choice |
| 2 | `combat-rules-1-035` | [`Combat/src/Rules/Display.cs:11`](<../../Combat/src/Rules/Display.cs#L11>) | Display.Size is always 1 | DESIGN.md:366 documents it as the display's size switch, set from the code; numbers UNDECIDED |
| 2 | `combat-rules-1-019` | [`Combat/src/Rules/Grapple.cs:20`](<../../Combat/src/Rules/Grapple.cs#L20>) | Wrestler.Soldier matters only in the same stamina-off fallback | DESIGN.md:965 documents the breath a soldier gets in a hold when exhaustion is off |
| 2 | `combat-rules-1-023` | [`Combat/src/Rules/Grapple.cs:242`](<../../Combat/src/Rules/Grapple.cs#L242>) | CameWinded is read only by RanOut | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 2 | `combat-rules-1-024` | [`Combat/src/Rules/Grapple.cs:372`](<../../Combat/src/Rules/Grapple.cs#L372>) | CameWinded assignments, for the switched-off older rule | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 2 | `damage-src-1-020` | [`Damage/src/Game/HitInput.cs:102`](<../../Damage/src/Game/HitInput.cs#L102>) | _whole set for a switched-off rule | Tuning.GameWindUpForce choice |
| 2 | `damage-src-2-005` | [`Damage/src/Rules/Tuning.cs:247`](<../../Damage/src/Rules/Tuning.cs#L247>) | ScaleOverMailItems: interim list whose own exit condition is met | Damage without Gear, DESIGN.md:106 |
| 2 | `gear-1-018` | [`Gear/list/Report.cs:101`](<../../Gear/list/Report.cs#L101>) | Numbers(): dump of Damage's tuning, only for that check | Falls or stays with gear-1-015 |
| 2 | `map-1-029` | [`RegionMovement/src/BlockPrompt.cs:88`](<../../RegionMovement/src/BlockPrompt.cs#L88>) | Button and text variants for more than one action | DESIGN.md:454 |
| 2 | `map-2-029` | [`RegionMovement/src/Rules/Detachments.cs:10`](<../../RegionMovement/src/Rules/Detachments.cs#L10>) | DetachmentTask.Shadow is never used | DESIGN.md:552 |
| 2 | `map-2-027` | [`RegionMovement/src/Rules/FieldParty.cs:13`](<../../RegionMovement/src/Rules/FieldParty.cs#L13>) | FieldParty.Strength is never set | planned rules, DESIGN.md sections 5-6; owner decides |
| 2 | `map-2-032` | [`RegionMovement/src/Rules/StagedBattle.cs:90`](<../../RegionMovement/src/Rules/StagedBattle.cs#L90>) | StagedBattle.Trapped is never set | DESIGN.md:564 |
| 2 | `technology-029` | [`Technology/src/Rules/Options.cs:18`](<../../Technology/src/Rules/Options.cs#L18>) | MastersForHire is never switched off | Technology/DESIGN.md:360 and OPTIONS.md:414 name MastersForHire as the built switch of an open choice |
| 2 | `technology-033` | [`Technology/tests/CraftTests.cs:91`](<../../Technology/tests/CraftTests.cs#L91>) | Test of the never-released version 1 | as technology-032 |
| 1 | `battleai-1-016` | [`BattleAI/src/Game/CarefulSoldiers.cs:398`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L398>) | Fallback call to the old guard hint | as battleai-1-013 |
| 1 | `combat-game-3-018` | [`Combat/src/Pacing.cs:30`](<../../Combat/src/Pacing.cs#L30>) | Guarded pace for a lock without the stance can never apply | DESIGN.md:560 'Choices.Stance = false brings back free movement', DESIGN.md:563 'or without it while locked on within 5 m'; Choices.cs:84-88; ASSETS.md:135 names … |
| 1 | `combat-game-3-021` | [`Combat/src/PlayerControls.cs:42`](<../../Combat/src/PlayerControls.cs#L42>) | Field of the ineffective guard-side timer | Choices.cs:102-103 'The others count only with BlockBy.Game'; DESIGN.md:933 describes the ByItselfOrPlayer hold; same package as combat-game-3-019 |
| 1 | `combat-game-3-022` | [`Combat/src/PlayerControls.cs:124`](<../../Combat/src/PlayerControls.cs#L124>) | Reset of the ineffective guard-side timer | Choices.cs:102-103 'The others count only with BlockBy.Game'; DESIGN.md:933 describes the ByItselfOrPlayer hold; same package as combat-game-3-019 |
| 1 | `combat-game-3-020` | [`Combat/src/PlayerControls.cs:406`](<../../Combat/src/PlayerControls.cs#L406>) | Timer for a guard side that lapses, with a setting under which it never does | Choices.cs:102-103 'The others count only with BlockBy.Game'; DESIGN.md:933 describes the ByItselfOrPlayer hold; same package as combat-game-3-019 |
| 1 | `combat-rules-1-027` | [`Combat/src/Rules/GrabPick.cs:62`](<../../Combat/src/Rules/GrabPick.cs#L62>) | Text "too winded to grab" can never be shown | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 1 | `combat-rules-1-026` | [`Combat/src/Rules/Grapple.cs:64`](<../../Combat/src/Rules/Grapple.cs#L64>) | NoGrab.Winded refusal, never reached | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 1 | `combat-rules-1-025` | [`Combat/src/Rules/Grapple.cs:410`](<../../Combat/src/Rules/Grapple.cs#L410>) | Out-of-breath ending, never reached | DESIGN.md:915: the older rule is kept as a setting (Choices.HoldEndsWhenEmpty) |
| 1 | `combat-tests-2-026` | [`Combat/tests/Program.cs:377`](<../../Combat/tests/Program.cs#L377>) | Tests holding a drawn swing, which the owner abolished | Combat/DESIGN.md:717 'Off with Choices.SwingsGo' |
| 1 | `damage-tests-1-023` | [`Damage/check/RealCombat.cs:216`](<../../Damage/check/RealCombat.cs#L216>) | Fallback for Combat before 0.16.5 | Damage/AGENTS.md:84 (support matrix) |
| 1 | `damage-src-1-022` | [`Damage/src/Game/InjuryLogic.cs:314`](<../../Damage/src/Game/InjuryLogic.cs#L314>) | HoldHits off-switch never set off | open choice, DESIGN section 11 l |
| 1 | `damage-src-1-024` | [`Damage/src/Game/Soldiers.cs:85`](<../../Damage/src/Game/Soldiers.cs#L85>) | Own list of scale-over-mail items doubles Gear's | Damage without Gear, DESIGN.md:106 |
| 1 | `gear-1-017` | [`Gear/list/Report.cs:75`](<../../Gear/list/Report.cs#L75>) | Check that only guards Before() | Falls or stays with gear-1-015 |
| 1 | `technology-032` | [`Technology/src/Rules/StateSave.cs:10`](<../../Technology/src/Rules/StateSave.cs#L10>) | Save format version 1 was never in any game | Technology/DESIGN.md:345 documents 'version 2; reads version 1' |
| 0 | `battleai-1-012` | [`BattleAI/src/Rules/Choices.cs:12`](<../../BattleAI/src/Rules/Choices.cs#L12>) | InCharge.SmallFights is never set outside a test | DESIGN 4.10 table: CareInCharge 'Never, or only below 40 men on his side' |
| 0 | `combat-game-3-019` | [`Combat/src/PlayerControls.cs:287`](<../../Combat/src/PlayerControls.cs#L287>) | Controls for the older block (BlockBy.Game) | DESIGN.md:134 'Choices.Block = BlockBy.Game brings the older way back'; Choices.cs:96-100; check/Program.cs:97-105 'It still has to work' |
| 0 | `gear-2-030` | [`Gear/src/Rules/Supply.cs:57`](<../../Gear/src/Rules/Supply.cs#L57>) | Refill's 'most' parameter is never passed | The documented daily limit per place (Supply.cs:46, DESIGN.md 16 'A day's work: town 40 arms') once refills are connected |
| 0 | `map-2-037` | [`RegionMovement/src/Rules/BigArmyRules.cs:29`](<../../RegionMovement/src/Rules/BigArmyRules.cs#L29>) | OrderSlowness: parties is never passed | planned rules, DESIGN.md sections 5-6; owner decides |
| 0 | `skills-troop-028` | [`Skills/src/Rules/Tuning.cs:52`](<../../Skills/src/Rules/Tuning.cs#L52>) | Four rule switches never set outside tests | DESIGN section 13 questions 2, 3, 4, 6 |

</details>

## OWNER-3

**Has `RegionMapCheck` done its job?** 12 findings, 792 lines. **Suggestion:** remove the module.

It proved once, on 2026-12-21, that our reader understands the game's map file, and the answer is written down. Its guide keeps it for a game update that changes the map, but the Map mod already refuses a map that doesn't fit. If it stays, about 200 of these lines can still go, because it can share the navmesh reader.

## OWNER-4

**May the grapple display live in one place?** 3 findings, 482 lines. **Suggestion:** yes.

- `GrappleHudVM.cs` and `OverhaulGrapple.xml` stand in both `Assets/U7-grapple` and `Combat`, byte for byte the same. Combat can build from the copy in `Assets`.
- The browser mock-up `Assets/U7-grapple/index.html` still waits for your review (`ASSETS.md:323`). The display is in the game now. If you judge it there, the mock-up can go.

## OWNER-5

**Where do the options tables live?** 9 findings, 226 lines. **Suggestion:** only in `OPTIONS.md`, with a link from each `DESIGN.md`.

`OPTIONS.md` is made from the tables in the modules (`OPTIONS.md:3`), so every table exists twice. Some have drifted apart, and agents can read two different answers.

## OWNER-6

**May test reports that check nothing run only when asked for?** 17 findings, 108 lines. **Suggestion:** yes. Keep them behind a `--table` switch, as Damage does, because the design documents quote their figures.

<details>
<summary>All 17</summary>

| Lines | Id | Where | What | Why it is still there |
|--:|---|---|---|---|
| 17 | `combat-tests-2-015` | [`Combat/tests/FightTests.cs:428`](<../../Combat/tests/FightTests.cs#L428>) | About 50 simulated match-ups of 1,000 fights each, printed and never checked | Combat/DESIGN.md:109-131 tables and BattleAI/DESIGN.md:482 quote these figures |
| 14 | `combat-tests-1-003` | [`Combat/tests/AimTests.cs:167`](<../../Combat/tests/AimTests.cs#L167>) | Hit tables are printed, never asserted | Combat/DESIGN.md:1065 'The test prints the whole table for 1, 10, 30 and 100 archers'; could move behind a --table switch as Damage/tests has |
| 14 | `combat-tests-1-013` | [`Combat/tests/BurstTests.cs:36`](<../../Combat/tests/BurstTests.cs#L36>) | Burst tables printed without assertion | Combat/DESIGN.md:255-265 holds this very table |
| 9 | `campaign-aftermath-014` | [`Aftermath/tests/Program.cs:128`](<../../Aftermath/tests/Program.cs#L128>) | --table report is nearly contained in --simulate | Aftermath/AGENTS.md:44 documents --table; the owner may use it |
| 9 | `gear-2-012` | [`Gear/tests/Program.cs:249`](<../../Gear/tests/Program.cs#L249>) | --table prints broken-weapon shares, asserts nothing | Gear/AGENTS.md: 'For the table of broken weapons in DESIGN.md 4 (on hold, for tuning): dotnet run --project Gear\tests -- --table' |
| 8 | `combat-tests-2-017` | [`Combat/tests/Program.cs:48`](<../../Combat/tests/Program.cs#L48>) | Strain table printed, not checked | Source of the strain table in Combat/DESIGN.md:224-236 (section 4, not 5), same rows and columns |
| 7 | `combat-tests-1-019` | [`Combat/tests/ExhaustionTests.cs:122`](<../../Combat/tests/ExhaustionTests.cs#L122>) | Soldiers' parry table printed without assertion | Combat/DESIGN.md:465-470 table of soldiers' parries |
| 6 | `combat-tests-1-016` | [`Combat/tests/BurstTests.cs:107`](<../../Combat/tests/BurstTests.cs#L107>) | Swing timing table printed without assertion | Combat/DESIGN.md:740-749, the start-to-contact table |
| 6 | `combat-tests-2-016` | [`Combat/tests/FightTests.cs:408`](<../../Combat/tests/FightTests.cs#L408>) | Say() serves only the printed report | as combat-tests-2-015 |
| 5 | `combat-tests-2-020` | [`Combat/tests/GrappleTests.cs:250`](<../../Combat/tests/GrappleTests.cs#L250>) | Hold-blow table printed; only the dagger is asserted | Source of the table in Combat/DESIGN.md:921-928 (0.54/0.84/0.84 s, 18/14/31%) |
| 4 | `combat-tests-2-019` | [`Combat/tests/Program.cs:508`](<../../Combat/tests/Program.cs#L508>) | Guard speed table printed, not checked | Source of the table in Combat/DESIGN.md:282-292 |
| 3 | `map-3-039` | [`RegionMovement/tests/AwarenessChecks.cs:42`](<../../RegionMovement/tests/AwarenessChecks.cs#L42>) | Lookout/camouflage table is printed only | tuning of ScoutingRules, if the owner still reads it |
| 2 | `technology-012` | [`Technology/tests/Simulation.cs:295`](<../../Technology/tests/Simulation.cs#L295>) | Option runs "trade doesn't teach" and "game's gear prices" are printed, never asserted | DESIGN.md section 15 table; TradeTeaches is an open option (DESIGN.md:359) |
| 1 | `combat-tests-1-018` | [`Combat/tests/ContestTests.cs:144`](<../../Combat/tests/ContestTests.cs#L144>) | 1,000 simulated fights whose result is thrown away | Combat/DESIGN.md:828 'Mace seizes a sword' row |
| 1 | `damage-src-2-019` | [`Damage/src/Game/SubModule.cs:53`](<../../Damage/src/Game/SubModule.cs#L53>) | Probably stale: 'has not been tested in the game yet' | open item DESIGN.md:478 |
| 1 | `technology-011` | [`Technology/tests/Simulation.cs:292`](<../../Technology/tests/Simulation.cs#L292>) | Option run "one craft" is printed, never asserted | Technology/DESIGN.md section 15 option table is copied from this run; option SplitCrafts is still open |
| 1 | `technology-013` | [`Technology/tests/Simulation.cs:299`](<../../Technology/tests/Simulation.cs#L299>) | Option run "long roads, more caravans" is printed, never asserted | DESIGN.md section 15 table; LongRoads is an open option |

</details>
