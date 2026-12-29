# Removals and corrections

[Back to the decisions](README.md). Every row and its evidence is in [findings-removals.csv](findings-removals.csv).

*Edit in place* means that something is corrected or shortened within a line, so no whole line goes. A finding that lies inside another module's planned code (OWNER-1) only matters if that code stays.

## CUT-1

**Decide:** delete code that nothing uses? 107 findings, 219 lines: 93 to delete, 1 to shorten, 13 to edit in place. **Suggestion:** yes, first of the CUT batches.

- **Contains:** fields that are written and never read, methods without a caller, unused imports, and helpers in shipped code that only tests call.
- **What could go wrong:** something reaches the code by name at run time. The second agent looked for that. A build finds nearly everything else.
- **Side effect:** some tests go with the code they test, so pass counts quoted in the guides change.

**Check these five.** The two largest and three drawn at random. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `skills-troop-008` | [`Skills/src/Rules/WeaponSkills.cs:22`](<../../Skills/src/Rules/WeaponSkills.cs#L22>) | WeaponSkills.Slot (string names) duplicates NewSkills.Slot; only tests and check call it | Callers: tests:50 and check/Program.cs:59 only. Shipped code (WeaponList.cs:24, NewSkills Read/With, Report.Ours) uses NewSkills.Slot:119-131, which the compiler and patchcheck line 30 check against the real game. |
| `skills-troop-044` | [`Skills/check/Program.cs:171`](<../../Skills/check/Program.cs#L171>) | Undocumented --table dump | grep --table: documented for Gear, Damage and Aftermath tests, never for Skills\check. AGENTS.md and DESIGN name only --list and --compare, which show the same numbers. Line 169 and the 'table' parameter (34, 119) go too, so about 13 lines. |
| `combat-rules-1-036` | [`Combat/src/Rules/Contest.cs:329`](<../../Combat/src/Rules/Contest.cs#L329>) | Contest.Part.BlowStart is written and never read | Contest.Part is private; BlowStart appears only at 117 and 329. The field at 117 goes in place. |
| `autoresolve-contracts-021` | [`AutoResolve/src/Rules/Inputs.cs:15`](<../../AutoResolve/src/Rules/Inputs.cs#L15>) | SafeBlows.FellBack: counter only a test reads | Written at Inputs.cs:30, read only at FieldTests.cs:115, where the equalities of ToFell already prove which pairs fell back. Not in the docs. Also edit line 30 and that test. |
| `map-1-037` | [`RegionMovement/src/RegionFile.cs:18`](<../../RegionMovement/src/RegionFile.cs#L18>) | Seat.KindName never read | grep KindName over all files: only the declaration, RegionFile.cs:19. Not in any interface, XML or reflection string; the class is loaded by hand, not by a serializer. |

<details>
<summary>Per module</summary>

| Module | Findings | Lines |
|---|--:|--:|
| Skills | 21 | 81 |
| Combat | 17 | 23 |
| Assets | 8 | 20 |
| Damage | 9 | 17 |
| RegionMovement | 14 | 16 |
| Units | 4 | 15 |
| Gear | 4 | 11 |
| AutoResolve | 7 | 10 |
| BattleAI | 7 | 7 |
| Technology | 6 | 7 |
| CampaignManager | 4 | 6 |
| Aftermath | 1 | 3 |
| RegionPainter | 3 | 1 |
| tools | 1 | 1 |
| TroopArmour | 1 | 1 |

</details>

## CUT-2

**Decide:** delete or repair tests that prove nothing? 68 findings, 114 lines: 48 to delete, 20 to edit in place. **Suggestion:** yes.

- **Contains:** tests that can't fail, tests that repeat another one, and printouts without a check. Those marked *edit in place* are repaired and not deleted.
- **What could go wrong:** a repaired test may fail and show a real bug. That is a good outcome, but it needs a look.
- **Side effect:** pass counts quoted in the guides change.

**Check these five.** The two largest and three drawn at random, not from the sample already read again. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `damage-tests-2-003` | [`Damage/tests/Program.cs:602`](<../../Damage/tests/Program.cs#L602>) | Old-wear against new-wear comparison on fresh armour is identical by construction | OldWear is read only in Armour.Lost/LostToBlows (0 when Wear is 0), ArmourWear.From, and the limits at HitRules.cs:106 and 170; none can change the damage of a first hit on new armour, and a new coat is made for every shot. No plausible change turns 617 red. The rest is a printed before/after table no guide asks for. 'flying' … |
| `battleai-3-028` | [`BattleAI/tests/CareTests.cs:460`](<../../BattleAI/tests/CareTests.cs#L460>) | Duel comparison only prints | No Check; not among the documented report modes; DESIGN doesn't cite the figures. It is the only setter of CrowdSim.InLine, which can then go too. |
| `gear-2-044` | [`Gear/tests/Program.cs:126`](<../../Gear/tests/Program.cs#L126>) | Random stock test for swords is covered by the wider one | ArmsTests.cs:54-73 runs 20,000 steps over all kinds with Break, AddSpares and Refill plus Improve, Resize, TryEquip, Split/Join and checks the same total, no negatives and armed &lt;= needed. For Swords the group holds only one kind, so its group check equals the per-rack one here. Pass count falls by 1. |
| `combat-tests-2-006` | [`Combat/tests/ShortBlockTests.cs:38`](<../../Combat/tests/ShortBlockTests.cs#L38>) | The wind-up in this check cancels out | next - answer = Rests(0.5) - After(s); draw cancels, so WindUp is not tested. The rest is a real check. Drop draw in place. |
| `technology-008` | [`Technology/tests/EconomyTests.cs:139`](<../../Technology/tests/EconomyTests.cs#L139>) | Save round trip compares the loaded shops with themselves | m2 is again["w2"], and again holds exactly w2, w4, w5: both sides write the same objects. LosingDays, DaysHere, Closed and all of w4/w5 are not compared with what was saved. Repair in place: compare WriteShops(again.Values) with kept; order and R-format floats match, so it would pass. |

<details>
<summary>Per module</summary>

| Module | Findings | Lines |
|---|--:|--:|
| Damage | 11 | 34 |
| Combat | 18 | 26 |
| BattleAI | 8 | 20 |
| Gear | 8 | 17 |
| Aftermath | 4 | 9 |
| CampaignManager | 5 | 4 |
| RegionMovement | 3 | 1 |
| Units | 3 | 1 |
| Technology | 2 | 1 |
| tools | 1 | 1 |
| AutoResolve | 3 | 0 |
| Assets | 1 | 0 |
| Skills | 1 | 0 |

</details>

## CUT-3

**Decide:** merge code that is written out more than once? 137 findings, 313 lines: 33 to delete, 84 to shorten, 20 to edit in place. **Suggestion:** yes, after CUT-1.

- **Contains:** repeated helpers, constants and blocks within a module.
- **Separate part:** 33 of these (66 lines) move the game folder defaults into the root `Directory.Build.props` and the build scripts into one shared script. That touches nearly every project, so it lands alone and is built for all modules. To leave it out, write *CUT-3 except shared build files*.
- **What could go wrong:** this rewrites working code to save few lines. The copies were compared, but small differences are easy to lose.

**Check these five.** The two largest and three drawn at random, not from the sample already read again. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `assets-tools-038` | [`Assets/A11-pushoff/push.py:24`](<../../Assets/A11-pushoff/push.py#L24>) | swing and sword_at repeated from the throw script | swing: push.py clamps and ramps, throw.py returns early at both ends; values agree (sin(pi)^2 is about 1e-32). All throw.py calls pass lift, all push.py calls use the default, so .07 stays the default. sword_at is throw.py's with extra_rot=(0,0,0) (identity). push.py already imports from duo.py; moving throw.py's copies there … |
| `combat-game-1-006` | [`Combat/src/Aiming.cs:292`](<../../Combat/src/Aiming.cs#L292>) | BuildSoldierShooter repeats BuildShooter | The two builders share Shot/Skill/Bow/SkillNeeded/Riding/Fitness line for line. Real differences: Footing (soldiers fixed HorseTrot/Standing), Tired source, Winded and Settled only for the player, settledFor side effect. One base builder with footing and tired; player adds Winded/Settled. |
| `battleai-3-006` | [`BattleAI/tests/CareTests.cs:288`](<../../BattleAI/tests/CareTests.cs#L288>) | Weapon lengths declared again as local constants | same weapon-length constants as tests/Program.cs:94, values compared. Goes if one class-level set is made in partial class Program (adds one line, counted at none of the seven). |
| `damage-tests-1-045` | [`Damage/check/RealGear.cs:19`](<../../Damage/check/RealGear.cs#L19>) | Same BindingFlags constant in every file | Same four flags as Checks.Any (Checks.cs:76, private). Making that internal and adding one 'global using static Checks;' removes the line in RealGear.cs without touching its uses. The one line that adds is paid for by the same constant in WithCombat.cs:26 and WithRanged.cs:17, which weren't reported. Cosmetic. |
| `assets-tools-044` | [`Assets/A22-guardwalk/walk.py:123`](<../../Assets/A22-guardwalk/walk.py#L123>) | Same four-line movie epilogue in every script | As assets-tools-040; this copy is counted as the price of the helper. |

<details>
<summary>Per module</summary>

| Module | Findings | Lines |
|---|--:|--:|
| Damage | 34 | 65 |
| BattleAI | 28 | 42 |
| Combat | 18 | 37 |
| RegionMovement | 10 | 37 |
| Skills | 7 | 37 |
| Gear | 8 | 25 |
| Units | 6 | 24 |
| Assets | 7 | 21 |
| RegionPainter | 3 | 10 |
| tools | 2 | 7 |
| CampaignManager | 4 | 3 |
| Technology | 4 | 2 |
| TroopArmour | 1 | 2 |
| AutoResolve | 3 | 1 |
| Aftermath | 2 | 0 |

</details>

## CUT-4

**Decide:** make small simplifications? 220 findings, 260 lines: 100 to delete, 20 to shorten, 100 to edit in place. **Suggestion:** yes, after CUT-1.

- **Contains:** wrappers that only pass a call on, handling of cases that can't happen, options nobody sets, support for versions nobody runs, and wrong or misplaced comments.
- **What could go wrong:** a guard that looks useless today may be wanted later. For each one the callers were checked.
- **Read `combat-game-3-010` even if you skip the rest:** it replaces the hand-made event in `Men.cs`, and one listener's error must still not silence the next.

**Check these five.** The two largest and three drawn at random, not from the sample already read again. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `combat-game-2-006` | [`Combat/src/Dot.cs:13`](<../../Combat/src/Dot.cs#L13>) | Three hand-written settable properties where the class already has a shorter pattern | Nobody outside DotVM sets them (check/Program.cs:671-677 calls Show and reads). XML binds getters only, as IsLeft..IsTopUp already do. DotSign.Hidden is 0, so the default is right. |
| `combat-game-3-010` | [`Combat/src/Men.cs:62`](<../../Combat/src/Men.cs#L62>) | Hand-made event with a copied listener array where a plain event would do | Lines 62-77 (16) become a field-like event plus the comment. Sole subscriber path Bridge.cs:238. check/Program.cs:278-310 tests that a failing listener does not silence the next: needs GetInvocationList() in TellNews (361), fetched once before the loop, and != null in Tell (184). Differences: old code accepts a null listener … |
| `map-1-033` | [`RegionMovement/src/SubModule.cs:205`](<../../RegionMovement/src/SubModule.cs#L205>) | Reset after a failed SetUpDistances undoes nothing | SetUpDistances assigns its fields only at 109-111, after the last throw at 107; what follows is indexing a list of at least 20 and formatting. After an exception the fields are still in their reset state. |
| `map-3-021` | [`RegionMovement/src/SubModule.cs:115`](<../../RegionMovement/src/SubModule.cs#L115>) | Comment claims the AI returns to the game's own rules after an error; it only partly does | Confirmed by reading: after Reset, Knows answers true and no danger or guard is counted, but Map stays set, so MayEngage still limits the AI to one block (AiAwareness.cs:172), CanCatch still zeroes scores (183) and block distances stay. Correct the wording in place; DESIGN.md:514 ("scouting and block lists switch off") is the … |
| `damage-tests-2-034` | [`Damage/tests/Reports.cs:47`](<../../Damage/tests/Reports.cs#L47>) | History note | The text of the assertion at 49 already says which columns come last; the version note adds nothing. |

<details>
<summary>Per module</summary>

| Module | Findings | Lines |
|---|--:|--:|
| Combat | 62 | 91 |
| Damage | 36 | 46 |
| Assets | 20 | 40 |
| BattleAI | 23 | 23 |
| Gear | 16 | 16 |
| Technology | 7 | 14 |
| RegionMovement | 22 | 13 |
| tools | 5 | 4 |
| AutoResolve | 3 | 4 |
| Aftermath | 1 | 4 |
| Skills | 8 | 3 |
| Units | 8 | 1 |
| Contracts | 3 | 1 |
| CampaignManager | 5 | 0 |
| TroopArmour | 1 | 0 |

</details>

## CUT-5

**Decide:** take on 40 riskier clean-ups, 250 lines? **Suggestion:** not now. Pick single rows if one bothers you.

The gain is small next to the risk: display bindings, hand-built game structures and support for older libraries. Most need a test in the game. These are not sampled, so please don't approve the batch as a whole.

<details>
<summary>All 40</summary>

| Lines | Id | Where | What | Check result |
|--:|---|---|---|---|
| 55 | `combat-game-1-016` | [`Combat/src/BreathBar.cs:38`](<../../Combat/src/BreathBar.cs#L38>) | Nine hand-written bound properties beside StatusVM short form | Nine same-shaped properties; StatusVM.cs:40-69 shows the short form in the same module. Needs a shared base (moving StatusVM 36-45) and setters kept for Breath, IsShown, IsWinded (check/Program.cs:704) and … |
| 18 | `assets-tools-037` | [`Assets/A21-stepin/solo.py:71`](<../../Assets/A21-stepin/solo.py#L71>) | Solo.check and Duo.check are the same foot check | Compared line by line: same loop, held/slip/low logic and assert. Differences: actor loop, ground shift, planted(f,side) against planted(f,i,side), tolerances .0001/.0003 against .0002/.0004. One Pair method … |
| 18 | `combat-tests-1-028` | [`Combat/bridge/Bridge.cs:98`](<../../Combat/bridge/Bridge.cs#L98>) | Six one-line register methods | Purely a shorter form. A lambda passed to Try is its own method, compiled when Try invokes it, so the TypeLoadException would still be caught there; no reflection looks the names up. Not provable here without … |
| 14 | `combat-game-4-014` | [`Combat/src/BreathBar.cs:38`](<../../Combat/src/BreathBar.cs#L38>) | Ten hand-written notifying properties beside StatusVM's one-line ones | All ten properties share the one shape that StatusVM.Set/Number/Is/Word (StatusView.cs:39-44) already gives. Names, types and public getters must stay: OverhaulCombatBreath.xml binds them and … |
| 12 | `gear-2-028` | [`Gear/src/Rules/Ranged.cs:102`](<../../Gear/src/Rules/Ranged.cs#L102>) | Draw.ShakeAfter: tests only, and Combat has its own version | Tests are the only callers. The bridge (Bridge.cs:104) publishes SteadySeconds, Shake and ShakeGrowth; the growth formula is written out in Contracts.cs:307, and Combat works it out itself with its own settle … |
| 11 | `damage-src-1-001` | [`Damage/src/Game/InjuryLogic.cs:373`](<../../Damage/src/Game/InjuryLogic.cs#L373>) | Blow object built by hand (copy 2 of 4) | Compared all four initialisers (InjuryLogic.cs:264,373,412; Saddle.cs:130): same constants NoSound/BaseMagnitude 10/DamageCalculated/FillAsMeleeBlow(null,null,-1,-1), SwingDirection always equals Direction. … |
| 10 | `damage-src-1-002` | [`Damage/src/Game/InjuryLogic.cs:412`](<../../Damage/src/Game/InjuryLogic.cs#L412>) | Blow object built by hand (copy 3 of 4) | As damage-src-1-001; StrikeType is not set here while the others set Swing. Swing is 0 in the game's enum as far as known (not visible in the repo), so probably the same; Contact() at InjuryLogic.cs:400 passes … |
| 10 | `units-2-015` | [`Units/src/UnitStore.cs:505`](<../../Units/src/UnitStore.cs#L505>) | Reinforce repeats the fill-one-unit step of Join | A shared Fill helper would save nothing (helper costs what it saves). Better: give Join a `prefer` number (OrderByDescending(u => u.Number == prefer) first). The condition at 506 is exactly Join's own filter … |
| 9 | `battleai-2-013` | [`BattleAI/src/Rules/Pairing.cs:29`](<../../BattleAI/src/Rules/Pairing.cs#L29>) | PairRole and OpponentRole are the same idea twice | Possible, but differences: PairRole's default is Free, OpponentRole's is Main ('First, so that whoever says nothing has an opponent'), OpponentRole has None; CareLog sizes and prints by PairRole. Bond.Role … |
| 8 | `gear-2-040` | [`Gear/src/Rules/Spoils.cs:10`](<../../Gear/src/Rules/Spoils.cs#L10>) | Dress is Kit with another enum | Dress.From and PerMan equal Kit.From and Kit.PerMan apart from the enum. Needs a generic base with a static factory; Kit's Needed, Tiers and Tier stay. About 8 net. |
| 8 | `gear-2-039` | [`Gear/src/Rules/Spoils.cs:56`](<../../Gear/src/Rules/Spoils.cs#L56>) | Spoils.Yield repeats Loot.Yield | Same clamp, dictionary, rounding and dice order as Loot.Yield; differences: enum type, Fled, and Left(). A shared generic helper is possible, but its signature and two calls cost about half, so 8 lines net, … |
| 8 | `map-2-024` | [`RegionMovement/src/RegionRoute.cs:57`](<../../RegionMovement/src/RegionRoute.cs#L57>) | HoursFrom repeats the search loop of Find | Same Begin/Pop/stale/relax loop. Differences: no goal or heuristic, no _prev, and the "may end, not pass" test sits at pop instead of push. One search with an optional goal gives the same costs, and … |
| 8 | `assets-tools-100` | [`Units/tools/game-check.ps1:7`](<../../Units/tools/game-check.ps1#L7>) | Library resolver pasted from patch-check.ps1 | Same C# as patch-check.ps1:20-30 but for the class name. A dot-sourced tools/resolver.ps1 (about 12 lines) replaces 11+11 by 1+1: 8 net. CampaignManager/load-check.ps1:8 is a one-line variant inside another … |
| 7 | `technology-022` | [`Technology/src/Rules/SettlementState.cs:104`](<../../Technology/src/Rules/SettlementState.cs#L104>) | Gear, repair, troop and noble tiers worked out twice | Supply.Of (88-105) holds the same formulas and is what the contract would publish. GearTier stays: used by Workshops.CanMake, Simulation.cs:218 and most tests. RepairTier, TroopTier and NobleTroops (104-110) … |
| 6 | `autoresolve-contracts-030` | [`AutoResolve/tests/FieldTests.cs:89`](<../../AutoResolve/tests/FieldTests.cs#L89>) | Tests of figures from Damage 0.20.0 and older | Covers only the path of autoresolve-contracts-028/029; goes with them, not before. Line 95-97 then shrinks to the new figures. |
| 5 | `assets-tools-050` | [`Assets/A10-hold/hold.py:313`](<../../Assets/A10-hold/hold.py#L313>) | Movie render settings written twice | Eight equal ffmpeg settings. Differences: Pair.movie also sets fps and checks the clip. A module function ffmpeg(scene, path) in pair.py leaves reel() four lines (11 to 4) and costs two: 5 net, given the … |
| 5 | `gear-2-029` | [`Gear/tests/RangedTests.cs:37`](<../../Gear/tests/RangedTests.cs#L37>) | Tests of ShakeAfter | Lines 37-40 test only ShakeAfter; drop its clause in line 47 too. Goes with gear-2-028; pass count in AGENTS.md falls by 3. |
| 4 | `autoresolve-contracts-029` | [`AutoResolve/src/Rules/BattleRules.cs:123`](<../../AutoResolve/src/Rules/BattleRules.cs#L123>) | Knock-out arithmetic in Wound for old Damage figures | With knocks = 0: awake 1, knockedOut 0, after and standing unchanged, and line 127 already works out fallen. Same condition as 028. More goes with it: knock array 14, 66, 75, 84-87, two parameters, docs 99 and … |
| 4 | `combat-game-2-015` | [`Combat/src/Features.cs:156`](<../../Combat/src/Features.cs#L156>) | Reflection before/after comparison just to learn which switch was passed by ref | All public static bool fields of Features are switches starting true; no production assignment to false except the ref in TurnOff. Fresh() can set them all to true, dropping 156-158, 160 and the Off list (122, … |
| 4 | `damage-src-1-003` | [`Damage/src/Game/Saddle.cs:130`](<../../Damage/src/Game/Saddle.cs#L130>) | Blow object built by hand (copy 4 of 4) | As damage-src-1-001; differs from Topple only in CanDismount instead of KnockDown and in the victim. Lines 130-135 become one or two. |
| 4 | `damage-src-2-006` | [`Damage/src/Rules/Tuning.cs:76`](<../../Damage/src/Rules/Tuning.cs#L76>) | GameSkillForce switch for a question the owner has settled | See 1-023: owner settled it (DESIGN.md:368). One line must stay above the constants: bows go their own way, crossbows never had a rise. |
| 3 | `assets-tools-048` | [`Assets/A10-hold/hold.py:279`](<../../Assets/A10-hold/hold.py#L279>) | Save-and-remove-the-home-path code written twice | The home-path scrub (hold.py:279-286, pair.py:146-151) is the same five statements. hold.py does not import pair.py today: sharing needs a function header in pair.py plus three lines of path and import in … |
| 3 | `combat-tests-1-029` | [`Combat/bridge/Bridge.cs:84`](<../../Combat/bridge/Bridge.cs#L84>) | RegisterInitiative: same one-line pattern | As combat-tests-1-028; same condition. |
| 3 | `combat-tests-1-030` | [`Combat/bridge/Bridge.cs:132`](<../../Combat/bridge/Bridge.cs#L132>) | RegisterStrength: same one-line pattern | As combat-tests-1-028; same condition. |
| 2 | `autoresolve-contracts-028` | [`AutoResolve/src/Rules/Battle.cs:96`](<../../AutoResolve/src/Rules/Battle.cs#L96>) | Blows.KnockOut: support for Damage 0.20.0 and older | No writer of TroopFigures.KnockOut in Damage/src (TroopRules.cs:22 only declares it); Damage/tests/Program.cs:626 pins 0; installed is 0.21.1 (HANDOFFS.md, 2026-12-27 04:28) and this module was never installed … |
| 2 | `battleai-2-025` | [`BattleAI/src/Rules/Pairing.cs:54`](<../../BattleAI/src/Rules/Pairing.cs#L54>) | Paired.Helps is filled but read only by tests | No production reader. Line 256 goes too, so 3 lines. PairingTests 28, 52, 118, 132 must be rewritten through Opponent and Role. |
| 2 | `damage-tests-2-023` | [`Damage/tests/Program.cs:305`](<../../Damage/tests/Program.cs#L305>) | The strike-and-apply step is written out in seven places | The Resolve, Commit, body.Hit(...) core is the same in all places; what differs is Shaken (725 doesn't set it), the armour list, and whether health is counted. A helper that returns the HitResult saves 3 lines … |
| 2 | `units-2-020` | [`Units/src/UnitStore.cs:383`](<../../Units/src/UnitStore.cs#L383>) | Listener loop and catch in the store repeated in the bridge | One production listener (UnitTracker.cs:42) that only leads to Bridge.Pass, which guards each outside listener itself (Bridge.cs:41-43) and is checked with a failing listener by game-check.ps1:132-142. 383-385 … |
| 1 | `assets-tools-039` | [`Assets/A21-stepin/solo.py:14`](<../../Assets/A21-stepin/solo.py#L14>) | Guard pose constants retyped in five scripts | Same seven constants found in grab.py:52-68, duo.py:15-16,50-55, solo.py:14,45-52, push.py:34-35, throw.py:45-46,133-135. Naming them once in pair.py adds as many lines as it saves (FREE_HAND twice out, once … |
| 1 | `combat-tests-1-008` | [`Combat/tests/AimTests.cs:204`](<../../Combat/tests/AimTests.cs#L204>) | Depth-of-formation check tests the test's own simulation | Volley is the test's own simulation; 'more ranks catch more' holds for any positive spread, so line 204 can go. The prints 201-203 are the documented source of the 31/52/77/93% figures. |
| 1 | `damage-src-1-023` | [`Damage/src/Game/StatModel.cs:106`](<../../Damage/src/Game/StatModel.cs#L106>) | Switch back to a rule the owner dropped | The owner decided it (Damage/DESIGN.md:368, 'yes it can go'), off since 0.12.0 and played since. Only check/SkillForce.cs:51,62 sets it, to show the switch works and as a before/after figure. Goes with … |
| 1 | `technology-023` | [`Technology/src/Rules/SettlementState.cs:171`](<../../Technology/src/Rules/SettlementState.cs#L171>) | Mend repeats the Repair rule of Supply | Mend serves only MendTier (100) and RepairTier (104); goes with technology-021 and 022. If RepairTier stays, this must stay. |
| 1 | `skills-troop-066` | [`TroopArmour/make/Program.cs:16`](<../../TroopArmour/make/Program.cs#L16>) | Game folder worked out twice | Same expression as Game.Folder. Game's static fields are only strings, so reading Game.Folder in Main before the resolver is set should not load a TaleWorlds library; methods are bound only when compiled. … |
| 0 | `autoresolve-contracts-057` | [`AutoResolve/src/Rules/Watch.cs:69`](<../../AutoResolve/src/Rules/Watch.cs#L69>) | An exception from Damage leaves no trace in the watch | The catches must stay (an error mustn't reach the game; WatchTests.cs:111 tests it), but all three hide the reason, and AGENTS.md:67 then explains the fallback wrongly as 'not in time'. A Damage that always … |
| 0 | `autoresolve-contracts-050` | [`AutoResolve/tests/FieldTests.cs:38`](<../../AutoResolve/tests/FieldTests.cs#L38>) | "100 levies a side" passes for any battle that ends in GaveUp | Vacuous as said: only 'wiped out with unequal losses' fails. But the proposed repair would fail today: on the tie of finding 002 the attacker flees and loses men in four rounds of pursuit, so losses are not … |
| 0 | `combat-tests-2-027` | [`Combat/tests/Program.cs:280`](<../../Combat/tests/Program.cs#L280>) | The control simulator never runs with our own block | Confirmed: Play never sets ByHand, while PlayerControls sets it whenever Features.OwnBlock is on, so sequence tests run with a guard that rises by itself. Coverage gap: add a parameter, delete nothing. |
| 0 | `damage-tests-2-020` | [`Damage/tests/Distance.cs:55`](<../../Damage/tests/Distance.cs#L55>) | Distance.At repeats Reaching from the rules | The two don't behave the same: At returns null when he can't reach, which Fight, Average and Reaches depend on, and lets a swing land up to 0.93 of the length, while Reaching caps it at TroopSwingAt (0.78). … |
| 0 | `gear-1-028` | [`Gear/check/Gear.Check.csproj:17`](<../../Gear/check/Gear.Check.csproj#L17>) | Same game references and GameFolder default in every project | The reference list is needed per project. The GameFolder/GameBin pair could move to the root Directory.Build.props, which every project already reads: 25 csproj files hold the first line and 23 the second. … |
| 0 | `skills-troop-060` | [`Skills/patchcheck/OverhaulSkills.PatchCheck.csproj:8`](<../../Skills/patchcheck/OverhaulSkills.PatchCheck.csproj#L8>) | Game and Harmony paths repeated in every project | The finding is wrong that no Directory.Build.props exists: there is one at the root (HANDOFFS.md:105 'Don't remove it'). That makes the merge easier: GameFolder, GameBin and HarmonyBin with the same conditions … |
| 0 | `units-2-019` | [`Units/src/UnitsNow.cs:45`](<../../Units/src/UnitsNow.cs#L45>) | One exception from the loss-share provider turns it off for good, unlogged | Same as units-1-011, count once. Catch needed for old contracts; report once instead of silent. Services.TryGet itself doesn't throw; a provider's TryGet could. No provider is registered today (MODULES.md:164). |

</details>

## DOC-1

**Decide:** correct 140 statements in the guides that the code contradicts or that are out of date? **Suggestion:** yes, before anything else. Agents work from these files, so a wrong line causes wrong code.

The most harmful ones:

| Where | It says | The code says |
|---|---|---|
| [`Combat/AGENTS.md:134`](<../../Combat/AGENTS.md?plain=1#L134>) | Grappling and archery have no engine side | Both act in the game |
| [`CampaignManager/DESIGN.md:282`](<../../CampaignManager/DESIGN.md?plain=1#L282>) | Listen to `Reported` | New events only raise `EventReported` |
| [`MODULES.md:132`](<../../MODULES.md?plain=1#L132>) | `IAim`, `IHoldHits` and others are off or unpublished | They are published and used |
| [`OPTIONS.md:105`](<../../OPTIONS.md?plain=1#L105>) | Options h, k and l are off or not connected | All three are on |
| [`STATUS.md:144`](<../../STATUS.md?plain=1#L144>) | Heavy edges stand at *fast* | They stand at *Middle* |

- **What could go wrong:** the code may be what is wrong. Where a line records something the owner decided, the code gets questioned and the line stays.
- `STATUS.md`, `MODULES.md` and the other root files belong to the manager agent, which makes those edits.

**Check these five.** Drawn at random, not from the sample already read again. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `docs-1-033` | [`BattleAI/DESIGN.md:291`](<../../BattleAI/DESIGN.md?plain=1#L291>) | "Not connected, as IGrapples isn't published" | Correct in place: reason is wrong, state is right. Combat/bridge/Bridge.cs:17 registers IGrapples; BattleAI/bridge has no reader, by choice: ':456 Grabs stay Combat's ... We never use IGrapples; the first use would end that'. |
| `docs-2-076` | [`Skills/DESIGN.md:65`](<../../Skills/DESIGN.md?plain=1#L65>) | Flat damage "should go" in two places after it went | Went in Damage 0.12.0 (GameSkillForce = false); lines 360 and 418 of the same file say so. Same at 283. |
| `docs-1-085` | [`CampaignManager/DESIGN.md:282`](<../../CampaignManager/DESIGN.md?plain=1#L282>) | Wrong event name | Correct in place, harmful as written: Contracts.cs says Reported is 'the first draft ... Use EventReported', and the new Report(CampaignEvent) never raises Reported. The rule to stop listening when a campaign ends stays. |
| `docs-2-034` | [`RULES.md:22`](<../../RULES.md?plain=1#L22>) | State column stuck at the start of the project | State column says planned or offline for rules that act through Combat, Damage and Gear bridges. |
| `docs-2-084` | [`Technology/DESIGN.md:410`](<../../Technology/DESIGN.md?plain=1#L410>) | Bug history in the simulation notes | The floor on slow losses and the kinder stand-in world are needed to read the results; the paid-for-materials bug story is not. |

<details>
<summary>Per module</summary>

| Module | Findings |
|---|--:|
| root documents | 57 |
| Combat | 25 |
| BattleAI | 10 |
| Gear | 9 |
| Damage | 7 |
| Skills | 7 |
| AutoResolve | 4 |
| CampaignManager | 4 |
| Technology | 4 |
| Assets | 3 |
| tools | 3 |
| RegionMovement | 3 |
| Aftermath | 2 |
| Units | 2 |

</details>

## DOC-2

**Decide:** delete repeated or outdated text? 68 findings, 601 lines: 42 to delete, 26 to shorten. **Suggestion:** yes.

- **Contains:** settled notes in `HANDOFFS.md`, copies of interfaces that stand in `Contracts.cs`, file lists kept twice and tables from old versions.
- **What could go wrong:** history gets lost. Git keeps it, and open questions to the owner are merged into one place and not dropped.
- 16 of the 68 are marked medium risk, mostly because they sit next to open questions. To leave them out, write *DOC-2 except medium risk*.

**Check these five.** The two largest and three drawn at random, not from the sample already read again. One wrong is enough to reject the batch.

| Id | Where | Claim | Why it was judged safe |
|---|---|---|---|
| `docs-2-031` | [`HANDOFFS.md:323`](<../../HANDOFFS.md?plain=1#L323>) | Ten notes on Dodge Test 0.3.1 to 0.3.9 | Superseded steps of one experiment; tools/DodgeTest/DESIGN.md tells each version. Keep the open point of 0.3.9 in one line. |
| `docs-2-029` | [`HANDOFFS.md:238`](<../../HANDOFFS.md?plain=1#L238>) | 37-line list of uncommitted files from 12-26, all merged since | HANDOFFS.md:69 and 226 say all of it was merged; the wishes at 271-273 stand again at 71-77; line 4 has settled notes removed. |
| `docs-1-088` | [`CampaignManager/DESIGN.md:368`](<../../CampaignManager/DESIGN.md?plain=1#L368>) | File table kept twice | Same files as CampaignManager/AGENTS.md:15-29, in the same folder. Keep a line: GrowingPains.cs is an unused alternative (section 15 A), and Events.cs, Text.cs. |
| `docs-1-015` | [`Combat/DESIGN.md:323`](<../../Combat/DESIGN.md?plain=1#L323>) | Unbuilt contract proposal IStance, superseded | IStance and StabStopped appear nowhere else in the repo; needs met by Readiness.GuardSeconds/OpenSeconds, ICommitment.AttackTimes, IStepIn (Contracts.cs:441-515), all registered in Combat/bridge/Bridge.cs and read by Battle AI. Leave two lines: superseded by those, StabStopped never built. |
| `docs-2-083` | [`Technology/DESIGN.md:330`](<../../Technology/DESIGN.md?plain=1#L330>) | File table kept twice | Technology/AGENTS.md:15-29 names the same files; "no game types" is its line 31. Keep a link. |

<details>
<summary>Per module</summary>

| Module | Findings | Lines |
|---|--:|--:|
| root documents | 29 | 273 |
| BattleAI | 6 | 58 |
| CampaignManager | 6 | 58 |
| Gear | 3 | 50 |
| Technology | 3 | 47 |
| Damage | 6 | 44 |
| Combat | 6 | 35 |
| Units | 1 | 18 |
| Assets | 4 | 12 |
| tools | 1 | 4 |
| Skills | 2 | 1 |
| AutoResolve | 1 | 1 |

</details>
