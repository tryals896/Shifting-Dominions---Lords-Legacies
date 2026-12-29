# Bugs

[Back to the decisions](README.md). The evidence for each row is in [findings-bugs.csv](findings-bugs.csv). The fixes are suggestions; none has been written or tested.

## BUG-1

**Decide:** fix these three, each on its own? **Suggestion:** yes to all three.

### 1. The painter can erase saved regions

[`RegionPainter/index.html:957`](<../../RegionPainter/index.html#L957>), `map-3-001`

- **What happens:** when the saved regions arrive before `map.json`, the page stops while starting up. If the person then switches the view, it seems to work again but has loaded only one face. Painting one face then writes the whole block of 1,000 back and wipes the rest.
- **Evidence:** the crash and the loss were both reproduced by running the page in Node with a simulated browser and database.
- **Suggested fix:** call `rebuildGroups()` before the waiting data is applied, and allow editing only after that.
- **Watch out:** the owner uses their own published copy of this page, so the fix must be published there too. The painted map itself is not touched.

### 2. W stops working after a hit

[`Combat/src/Committing.cs:294`](<../../Combat/src/Committing.cs#L294>), `combat-game-1-001`

- **What happens:** you swing an axe or mace close to an enemy on foot and are hit during the swing. After that you can't walk forward until you swing again.
- **Evidence:** `TooNear` is set in one place only, line 322. The path for a man who was struck returns before it, so the flag stays on. `HoldPlayer` reads it every tick.
- **Suggested fix:** set `fight.TooNear = false` in the struck path.
- **Test in the game:** axe or mace, let yourself be hit in mid-swing, hold W.

### 3. The worst misses cost nothing

[`Combat/src/Rules/Commitment.cs:54`](<../../Combat/src/Rules/Commitment.cs#L54>), `combat-rules-1-001`

- **What happens:** after a miss you should be stuck for a moment. If that moment is longer than 1.5 s, it ends on the next tick instead. Long weapons, low skill and little breath get there.
- **Evidence:** the rules were copied to Python and stepped at 60 ticks a second. A spear stab that should cost 1.62 s cost 0.02 s.
- **Suggested fix:** the check looks meant for a clock that jumped back. `now < _since` tests that without cutting long recoveries short.
- **Watch out:** tired and unskilled fighters will be open for longer than they are today. Play a duel before keeping it.

## BUG-2

**Decide:** fix these ten in code that runs today? **Suggestion:** yes. Strike out any row you disagree with.

| Id | Where | What the player sees | Suggested fix |
|---|---|---|---|
| `battleai-1-001` | [`BattleAI/src/Game/CarefulSoldiers.cs:457`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L457>) | Soldiers hurt by arrows on the way in stop attacking for 5 s when they arrive, as if just hit hard. | Refresh the stored health when a man starts to think. |
| `battleai-2-001` | [`BattleAI/src/Rules/Engagement.cs:288`](<../../BattleAI/src/Rules/Engagement.cs#L288>) | In a tight line a soldier can start a new flurry at once, without the 4 s rest `BattleAI/DESIGN.md:375` asks for. | Count the flurry as finished also when he has no room to step back. Soldiers in lines will attack less, so compare the simulation tables. |
| `combat-game-2-001` | [`Combat/src/Grappling.cs:572`](<../../Combat/src/Grappling.cs#L572>) | Hitting a man who is reaching for you does not stop his grab. `Combat/DESIGN.md:868` says it does. | Mark him as struck when the blow lands during the reach. |
| `combat-game-2-002` | [`Combat/src/Grappling.cs:390`](<../../Combat/src/Grappling.cs#L390>) | Touch a wall once while holding someone, and the hold ends 0.4 s later though nobody pushes. | Clear `BlockedSince` when nobody pushes. |
| `combat-game-2-003` | [`Combat/src/Fighter.cs:164`](<../../Combat/src/Fighter.cs#L164>) | Stabs strain a guard by about 30% too much, mostly on shields. The speed-up we give weapons is taken out for swings but not for stabs. | Use `Plain` for stabs too. Shields will last longer against stabs. |
| `combat-game-3-003` | [`Combat/src/PlayerControls.cs:49`](<../../Combat/src/PlayerControls.cs#L49>) | Combat switched off with F10 stays off in the next battle, while the screen says everything is on. | Reset `_mode` at the start of a battle. |
| `combat-rules-2-001` | [`Combat/src/Rules/GuardTurn.cs:78`](<../../Combat/src/Rules/GuardTurn.cs#L78>) | With a shield, a mouse flick during an enemy stab cancels your parry and costs 4 breath. | Leave shield bearers out of the sweep rule, as `Combat/DESIGN.md:756` says. |
| `map-3-019` | [`RegionMovement/src/SubModule.cs:181`](<../../RegionMovement/src/SubModule.cs#L181>) | One unreadable `navmesh.bin` in any installed mod, even one that is switched off, turns the whole Map mod off. | Catch the error per file, note it and go on. `RegionMapCheck` already does this. |
| `map-3-002` | [`RegionPainter/index.html:695`](<../../RegionPainter/index.html#L695>) | In the painter, a name typed for one region is saved on the next region you pick. Reproduced with a simulated browser. | Remember the region when typing starts. |
| `map-3-003` | [`RegionPainter/index.html:816`](<../../RegionPainter/index.html#L816>) | In the painter, a region name that could not be saved is lost, but the page says "All changes saved". Reproduced with a simulated browser. | Try the failed name again before reporting success. |

## BUG-3

**Decide:** fix 31 small bugs in code that runs today, as one batch? **Suggestion:** yes.

- Most are wrong messages, wrong log figures or state left over from the last battle. A few change behaviour a little, all in rare cases.
- **Look at these two first,** because the fix is a choice: `battleai-2-005` (copying Damage's number straight over makes it worse) and `battleai-1-004` (counting men who run away may be meant for one of its two uses).

<details>
<summary>All 31</summary>

| Severity | Id | Where | What goes wrong |
|---|---|---|---|
| low | `battleai-1-003` | [`BattleAI/src/Game/CarefulSoldiers.cs:119`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L119>) | Men who fled the field are logged as fallen |
| low | `battleai-1-004` | [`BattleAI/src/Game/CarefulSoldiers.cs:475`](<../../BattleAI/src/Game/CarefulSoldiers.cs#L475>) | Enemies who run away still count as helpers and as further foes |
| low | `battleai-2-004` | [`BattleAI/src/Rules/Engagement.cs:182`](<../../BattleAI/src/Rules/Engagement.cs#L182>) | A helper's used-up waiting time (_yields) is carried to his next opponent |
| low | `battleai-2-003` | [`BattleAI/src/Rules/Engagement.cs:345`](<../../BattleAI/src/Rules/Engagement.cs#L345>) | A man who cannot make room judges the opening perfectly |
| low | `battleai-2-005` | [`BattleAI/src/Rules/Tuning.cs:135`](<../../BattleAI/src/Rules/Tuning.cs#L135>) | InsideShare 0.6 is a stale copy: Damage's ThrustNoBiteAt is 0.8 now |
| low | `campaign-aftermath-002` | [`CampaignManager/src/Rules/Recording.cs:51`](<../../CampaignManager/src/Rules/Recording.cs#L51>) | Forgetting an abandoned line also forgets earlier conquests of the same place |
| low | `combat-game-1-005` | [`Combat/src/BreathBar.cs:119`](<../../Combat/src/BreathBar.cs#L119>) | "No breath left" message appears once per game session, not per battle |
| low | `combat-game-1-002` | [`Combat/src/Committing.cs:206`](<../../Combat/src/Committing.cs#L206>) | Soldier left out after errors keeps his look locked |
| low | `combat-game-2-004` | [`Combat/src/Grappling.cs:284`](<../../Combat/src/Grappling.cs#L284>) | Grab warnings hard-code "right click" and ignore the setting and the bound key |
| low | `combat-game-3-007` | [`Combat/src/Initiatives.cs:39`](<../../Combat/src/Initiatives.cs#L39>) | Statistics counters raced from several threads |
| low | `combat-game-3-002` | [`Combat/src/Men.cs:279`](<../../Combat/src/Men.cs#L279>) | null == null: soldiers without a target log "strikes at you" once the player is dead |
| low | `combat-game-3-001` | [`Combat/src/Men.cs:320`](<../../Combat/src/Men.cs#L320>) | After the player dies every enemy blow is counted as "your side's" |
| low | `combat-game-3-004` | [`Combat/src/PlayerControls.cs:610`](<../../Combat/src/PlayerControls.cs#L610>) | Q or middle mouse on horseback (or unarmed) says "shooting stance"; on a horse it is dropped the next tick |
| low | `combat-game-3-006` | [`Combat/src/PlayerControls.cs:743`](<../../Combat/src/PlayerControls.cs#L743>) | _toldSides is never reset, so side logging dries up for the rest of the session |
| low | `combat-game-3-005` | [`Combat/src/PlayerControls.cs:752`](<../../Combat/src/PlayerControls.cs#L752>) | Giving up after errors leaves the game's own lock-on forced on |
| low | `combat-rules-1-003` | [`Combat/src/Rules/Controls.cs:165`](<../../Combat/src/Rules/Controls.cs#L165>) | StabTimeout also cuts short a wind-up that is already under way |
| low | `combat-tests-2-033` | [`Combat/src/Rules/GuardWear.cs:53`](<../../Combat/src/Rules/GuardWear.cs#L53>) | A parry after the rest time wipes the guard's wear instead of leaving a quarter |
| low | `combat-game-4-017` | [`Combat/src/SubModule.cs:43`](<../../Combat/src/SubModule.cs#L43>) | Failed contracts link still announces a green "is on" |
| low | `combat-game-4-004` | [`Combat/src/TestLog.cs:30`](<../../Combat/src/TestLog.cs#L30>) | When the log is full, the end-of-battle totals and ERRORS line are dropped silently |
| low | `combat-game-4-003` | [`Combat/src/TestLog.cs:45`](<../../Combat/src/TestLog.cs#L45>) | On-screen error notice appears only once per game session |
| low | `damage-src-1-029` | [`Damage/src/Game/HitLog.cs:213`](<../../Damage/src/Game/HitLog.cs#L213>) | Error outside a battle hides every error of the next one |
| low | `damage-src-1-032` | [`Damage/src/Game/InjuryLogic.cs:410`](<../../Damage/src/Game/InjuryLogic.cs#L410>) | Bleed-out credit goes by a reused soldier number |
| low | `damage-src-2-020` | [`Damage/src/Game/SubModule.cs:21`](<../../Damage/src/Game/SubModule.cs#L21>) | Contracts are connected again each time the main menu opens |
| low | `gear-1-002` | [`Gear/src/Game/LastingArmour.cs:210`](<../../Gear/src/Game/LastingArmour.cs#L210>) | Record of a dead lord can stay in the save for ever |
| low | `gear-2-001` | [`Gear/src/Rules/WornArmour.cs:113`](<../../Gear/src/Rules/WornArmour.cs#L113>) | Match hands a torn piece to the hero whose armour was whole |
| low | `map-2-002` | [`RegionMovement/src/ScoutGuard.cs:16`](<../../RegionMovement/src/ScoutGuard.cs#L16>) | Drive-off memory is not reset between campaigns |
| low | `map-3-005` | [`RegionPainter/index.html:760`](<../../RegionPainter/index.html#L760>) | Terrain sliders leave crossing times in the Movement view stale |
| low | `map-3-004` | [`RegionPainter/index.html:936`](<../../RegionPainter/index.html#L936>) | Clearing the search box jumps the map to the first settlement |
| low | `units-1-008` | [`Units/src/SubModule.cs:93`](<../../Units/src/SubModule.cs#L93>) | settings.txt that may not be read can break the start of a campaign |
| low | `units-2-007` | [`Units/src/UnitsConsole.cs:43`](<../../Units/src/UnitsConsole.cs#L43>) | Console help recommends train 0.1, a value the guides say can fail |
| low | `units-2-006` | [`Units/src/UnitsMission.cs:22`](<../../Units/src/UnitsMission.cs#L22>) | An agent number reused by a hero or outsider keeps the fallen soldier's unit |

</details>

## BUG-4

**Decide:** leave 38 bugs in rules that are off by default or not connected until the rule is switched on? **Suggestion:** yes, with one exception.

- **Exception, fix now:** [`AutoResolve/src/Rules/FieldBattle.cs:88`](<../../AutoResolve/src/Rules/FieldBattle.cs#L88>), `autoresolve-contracts-001`. Neighbouring dice seeds give almost the same run of numbers, so tables made from seeds 0 to 2999 are lopsided. The documented 59% for the ambush example is nearer 70%, checked with a Python copy. Figures in `OPTIONS.md:367`, `DESIGN.md:568` and Map's morale loss of 23 rest on it, so **the owner should see the new tables** before anyone retunes.
- Many of these sit inside the planned code of OWNER-1 or behind switches in OWNER-2. If that code goes, the bug goes with it.
- **When a rule is connected,** its open bugs here come first. Search the register for the file name.

<details>
<summary>All 38</summary>

| Severity | Id | Where | What goes wrong |
|---|---|---|---|
| medium | `autoresolve-contracts-001` | [`AutoResolve/src/Rules/FieldBattle.cs:88`](<../../AutoResolve/src/Rules/FieldBattle.cs#L88>) | Dice: neighbouring seeds give the same random stream shifted by one draw |
| medium | `campaign-aftermath-001` | [`CampaignManager/src/Rules/Director.cs:112`](<../../CampaignManager/src/Rules/Director.cs#L112>) | Pruning old events refunds the manager's budget |
| medium | `combat-rules-1-002` | [`Combat/src/Rules/Contest.cs:385`](<../../Combat/src/Rules/Contest.cs#L385>) | A soldier never follows a man who has not yet pulled away |
| medium | `technology-001` | [`Technology/src/Rules/SettlementState.cs:70`](<../../Technology/src/Rules/SettlementState.cs#L70>) | Saving and loading raises a settlement's "origin" (what it knew at the start) |
| medium | `units-1-001` | [`Units/src/Regroup.cs:45`](<../../Units/src/Regroup.cs#L45>) | Regrouping recreates men who were promoted, garrisoned or dismissed, not lost |
| low | `autoresolve-contracts-002` | [`AutoResolve/src/Rules/FieldBattle.cs:180`](<../../AutoResolve/src/Rules/FieldBattle.cs#L180>) | Exactly equal sides: the defender always wins a forecast |
| low | `autoresolve-contracts-003` | [`AutoResolve/src/Rules/FieldBattle.cs:273`](<../../AutoResolve/src/Rules/FieldBattle.cs#L273>) | Waiting for help uses the wrong round limit |
| low | `autoresolve-contracts-004` | [`AutoResolve/src/Rules/Watch.cs:194`](<../../AutoResolve/src/Rules/Watch.cs#L194>) | Reaching the log limit silently drops battles that are still waiting |
| low | `battleai-1-005` | [`BattleAI/src/Rules/Commander.cs:85`](<../../BattleAI/src/Rules/Commander.cs#L85>) | A commander without skill knows the enemy's share of evading riders exactly (rule not wired) |
| low | `battleai-1-002` | [`BattleAI/src/Rules/Conduct.cs:302`](<../../BattleAI/src/Rules/Conduct.cs#L302>) | Riders strike a fleeing unit for one tick, then pull out, again and again (rule not wired to the game) |
| low | `battleai-2-006` | [`BattleAI/src/Rules/Engagement.cs:492`](<../../BattleAI/src/Rules/Engagement.cs#L492>) | Circling step skips the length-1 clamp that every other step gets |
| low | `campaign-aftermath-004` | [`CampaignManager/src/Game/CampaignReader.cs:50`](<../../CampaignManager/src/Game/CampaignReader.cs#L50>) | Enemies can contain factions the snapshot does not hold |
| low | `campaign-aftermath-005` | [`CampaignManager/src/Rules/Catalogue.cs:80`](<../../CampaignManager/src/Rules/Catalogue.cs#L80>) | A rebel-kingdom event is called off when the rebels' main seat changes |
| low | `D13-new-1` | [`CampaignManager/src/Rules/Catalogue.cs:312`](<../../CampaignManager/src/Rules/Catalogue.cs#L312>) | Raiders due while the player is near are called off at once instead of waiting |
| low | `combat-game-1-003` | [`Combat/src/Contesting.cs:110`](<../../Combat/src/Contesting.cs#L110>) | One error in the hold animation leaves the arm control on |
| low | `damage-tests-1-001` | [`Damage/src/Game/DamageModel.cs:71`](<../../Damage/src/Game/DamageModel.cs#L71>) | Tuning.SeatRules=false does not bring back the game rule for riders |
| low | `damage-src-2-021` | [`Damage/src/Rules/BodyState.cs:65`](<../../Damage/src/Rules/BodyState.cs#L65>) | PlayerRule.UpSooner has no effect on knock-downs once Combat lets him choose |
| low | `gear-2-004` | [`Gear/src/Rules/Arrows.cs:31`](<../../Gear/src/Rules/Arrows.cs#L31>) | Best() picks fire arrows unasked and never returns blunt ones |
| low | `gear-2-003` | [`Gear/src/Rules/Stock.cs:119`](<../../Gear/src/Rules/Stock.cs#L119>) | A relative of the same or better tier is never swapped back for the right kind |
| low | `gear-2-002` | [`Gear/src/Rules/Supply.cs:103`](<../../Gear/src/Rules/Supply.cs#L103>) | RefillArrows can charge more gold than the purse holds |
| low | `gear-2-005` | [`Gear/src/Rules/Supply.cs:131`](<../../Gear/src/Rules/Supply.cs#L131>) | Loot reserve is filled by junk spares |
| low | `map-2-007` | [`RegionMovement/src/Rules/Detachments.cs:61`](<../../RegionMovement/src/Rules/Detachments.cs#L61>) | Every detachment of a party gets the same id |
| low | `map-2-006` | [`RegionMovement/src/Rules/Knowledge.cs:102`](<../../RegionMovement/src/Rules/Knowledge.cs#L102>) | Result of news depends on the order it arrives in |
| low | `map-2-005` | [`RegionMovement/src/Rules/Knowledge.cs:107`](<../../RegionMovement/src/Rules/Knowledge.cs#L107>) | A sighting faded to presence still gives the head count |
| low | `map-2-004` | [`RegionMovement/src/Rules/StagedBattle.cs:144`](<../../RegionMovement/src/Rules/StagedBattle.cs#L144>) | PauseAtNight variant: nobody can slip off from the main fight |
| low | `map-2-003` | [`RegionMovement/src/Rules/StagedBattle.cs:159`](<../../RegionMovement/src/Rules/StagedBattle.cs#L159>) | Reinforcements still join a fleeing side |
| low | `technology-006` | [`Technology/src/Rules/StoryEvents.cs:89`](<../../Technology/src/Rules/StoryEvents.cs#L89>) | After a load, protections that have run out count again until Day() has run |
| low | `technology-005` | [`Technology/src/Rules/Supply.cs:71`](<../../Technology/src/Rules/Supply.cs#L71>) | BreedersLooted promises horses even when the horse craft is too low |
| low | `technology-004` | [`Technology/src/Rules/WorkshopTrade.cs:156`](<../../Technology/src/Rules/WorkshopTrade.cs#L156>) | A shop whose town lost the craft reports NothingPays |
| low | `technology-002` | [`Technology/src/Rules/WorkshopTrade.cs:215`](<../../Technology/src/Rules/WorkshopTrade.cs#L215>) | Convert() takes 2,000 gold from a closed shop and leaves it closed for ever |
| low | `technology-003` | [`Technology/src/Rules/WorkshopTrade.cs:239`](<../../Technology/src/Rules/WorkshopTrade.cs#L239>) | MadeToday counts only the first batch, not all pieces of that good |
| low | `units-1-003` | [`Units/src/Depots.cs:243`](<../../Units/src/Depots.cs#L243>) | Men who escape a fallen depot can be fetched at the refuge before they arrive |
| low | `units-1-009` | [`Units/src/FollowerLogic.cs:146`](<../../Units/src/FollowerLogic.cs#L146>) | A person's favour is not always the same one |
| low | `units-1-005` | [`Units/src/UnitStore.cs:178`](<../../Units/src/UnitStore.cs#L178>) | Two units in one party can share a name after a transfer between lord and garrison |
| low | `units-2-002` | [`Units/src/UnitStore.cs:560`](<../../Units/src/UnitStore.cs#L560>) | Split names half of a hired company like a drilled unit |
| low | `units-2-003` | [`Units/src/UnitStore.cs:674`](<../../Units/src/UnitStore.cs#L674>) | After loading, new player units skip numbers used by lords |
| low | `units-2-004` | [`Units/src/UnitTracker.cs:181`](<../../Units/src/UnitTracker.cs#L181>) | Victory recruits are thrown away when midnight falls in another map event |
| low | `units-1-007` | [`Units/src/UnitTracker.cs:185`](<../../Units/src/UnitTracker.cs#L185>) | Homeland bonus for returning men works only inside a settlement |

</details>

## BUG-5

**Decide:** fix 19 bugs in tests, checks, tools and assets? **Suggestion:** yes. Nothing in the game changes.

- **The most useful one:** [`CampaignManager/load-check.ps1:22`](<../../CampaignManager/load-check.ps1#L22>), `campaign-aftermath-003`. The load check can report success without having checked anything.
- **It changes published figures:** [`Combat/tests/FightTests.cs:19`](<../../Combat/tests/FightTests.cs#L19>), `combat-tests-2-035`. The duel tests carry a copy of a Damage rule that no longer matches Damage. Fixing it moves the duel tables in the guides.

<details>
<summary>All 19</summary>

| Severity | Id | Where | What goes wrong |
|---|---|---|---|
| medium | `assets-tools-001` | [`Assets/A12-throw/throw.py:106`](<../../Assets/A12-throw/throw.py#L106>) | Failed throw: both bodies snap in one frame where the recovery begins |
| medium | `campaign-aftermath-003` | [`CampaignManager/load-check.ps1:22`](<../../CampaignManager/load-check.ps1#L22>) | Load check can exit 0 when it never checked anything |
| medium | `combat-tests-2-035` | [`Combat/tests/FightTests.cs:19`](<../../Combat/tests/FightTests.cs#L19>) | Hand copy of Damage's close-quarters rule does not match Damage |
| low | `assets-tools-002` | [`Assets/A15-A16-strikes/strikes.py:296`](<../../Assets/A15-A16-strikes/strikes.py#L296>) | Strike generator throws away its reach and seam results; a take is known to fail |
| low | `assets-tools-005` | [`Assets/A22-guardwalk/walk.py:31`](<../../Assets/A22-guardwalk/walk.py#L31>) | Walk directions: comment and printed label say right where the value means left |
| low | `battleai-3-044` | [`BattleAI/tests/BattleSim.cs:125`](<../../BattleAI/tests/BattleSim.cs#L125>) | A re-planning defender is judged as an attacker |
| low | `combat-tests-1-022` | [`Combat/check/Program.cs:42`](<../../Combat/check/Program.cs#L42>) | Nine later check groups never see the shipped settings |
| low | `combat-tests-1-014` | [`Combat/tests/BurstTests.cs:57`](<../../Combat/tests/BurstTests.cs#L57>) | Great axe check also passes when the guard never breaks |
| low | `damage-src-2-022` | [`Damage/DESIGN.md:559`](<../../Damage/DESIGN.md?plain=1#L559>) | HeavyEdges 'Fast' documented as 70%, code has 50% |
| low | `damage-tests-1-004` | [`Damage/check/RealCombat.cs:289`](<../../Damage/check/RealCombat.cs#L289>) | Renaming a Combat class removes checks without a failure |
| low | `damage-tests-1-002` | [`Damage/check/Riders.cs:67`](<../../Damage/check/Riders.cs#L67>) | Check "switched off, the game's own rule stands" does not look at the answer |
| low | `gear-1-001` | [`Gear/list/Rows.cs:107`](<../../Gear/list/Rows.cs#L107>) | List gives throwing axes 0.78 sharpness, Damage gives them 1 |
| low | `skills-troop-057` | [`Skills/check/MatchedList.cs:87`](<../../Skills/check/MatchedList.cs#L87>) | --list with a path of its own crashes when Skills\build is missing |
| low | `skills-troop-045` | [`Skills/check/Program.cs:174`](<../../Skills/check/Program.cs#L174>) | --table header has 13 columns, rows have 23 |
| low | `technology-007` | [`Technology/tests/Simulation.cs:133`](<../../Technology/tests/Simulation.cs#L133>) | Captured town can go to an arbitrary realm: FirstOrDefault returns town 0 when no neighbour is foreign |
| low | `skills-troop-064` | [`TroopArmour/make/Program.cs:107`](<../../TroopArmour/make/Program.cs#L107>) | Summary claims heaviest outfits when the armour part is off |
| low | `skills-troop-063` | [`TroopArmour/make/Program.cs:137`](<../../TroopArmour/make/Program.cs#L137>) | "Heaviest" ignores the material |
| low | `units-2-001` | [`Units/tests/LogicTests.cs:260`](<../../Units/tests/LogicTests.cs#L260>) | Scale test calls Day() with the wrong party id for all 120 garrisons |
| low | `assets-tools-004` | [`tools/patch-check.ps1:43`](<../../tools/patch-check.ps1#L43>) | Failure report itself fails when a step name is wrong |

</details>

## BUG-6

**Decide:** reproduce 10 likely bugs before anyone changes code? **Suggestion:** yes.

The code can go wrong as described, but whether it does depends on how the game engine behaves, and that can't be seen from this repository. Start with the four medium ones. `damage-src-1-031` is cheap to guard against even without a known trigger: one man's error stops bleeding and getting up for everyone after him.

<details>
<summary>All 10</summary>

| Severity | Id | Where | What goes wrong |
|---|---|---|---|
| medium | `combat-game-4-001` | [`Combat/src/Sprints.cs:21`](<../../Combat/src/Sprints.cs#L21>) | Sprints.Is reads a plain Dictionary from the engine's input threads |
| medium | `damage-src-1-031` | [`Damage/src/Game/InjuryLogic.cs:73`](<../../Damage/src/Game/InjuryLogic.cs#L73>) | One soldier's exception stops the tick for everybody |
| medium | `damage-src-1-030` | [`Damage/src/Game/InjuryLogic.cs:193`](<../../Damage/src/Game/InjuryLogic.cs#L193>) | A man hit again while lying is not slowed a second time |
| medium | `map-2-001` | [`RegionMovement/src/ScoutGuard.cs:94`](<../../RegionMovement/src/ScoutGuard.cs#L94>) | "Scouts drive off" message repeats every frame with two bands |
| low | `battleai-2-002` | [`BattleAI/src/Rules/Engagement.cs:280`](<../../BattleAI/src/Rules/Engagement.cs#L280>) | One wasted or parried first blow is counted twice when its end is told before the swing ends |
| low | `combat-game-1-004` | [`Combat/src/Aiming.cs:210`](<../../Combat/src/Aiming.cs#L210>) | A soldier the player controlled and then left gets no spread back |
| low | `combat-game-4-002` | [`Combat/src/StatusView.cs:135`](<../../Combat/src/StatusView.cs#L135>) | Bars at the bottom appear while the on-foot display is hidden on purpose |
| low | `damage-src-1-035` | [`Damage/src/Game/InjuryLogic.cs:367`](<../../Damage/src/Game/InjuryLogic.cs#L367>) | Helpless man killed or spared by different rules |
| low | `units-1-002` | [`Units/src/UnitTracker.cs:81`](<../../Units/src/UnitTracker.cs#L81>) | unit.wiped_out is not reported for a clan party destroyed in the battle |
| low | `units-2-005` | [`Units/src/UnitTracker.cs:228`](<../../Units/src/UnitTracker.cs#L228>) | A followed party that leaves a battle before it ends gets no battle experience |

</details>
