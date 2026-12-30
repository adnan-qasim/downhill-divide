# Downhill Divide changelog

From the first DailyDownhill prototype to the v0.10.0 roadmap. Originally compiled 28 December 2026 and extended through v0.9.2b.

[Daily Challenge](https://downhilldivide.vercel.app/) · [Party Mode](https://downhillparty.vercel.app/)

Daily Challenge and Party Mode have separate release histories. The early builds used prototype numbers. The first numbered public beta was v0.6.0.

## v0.9.2b — Close racing and controls

- Updated Party rider contact, dog encounters, smoke placement and the mud effect.
- Expanded control bindings to include mouse buttons.

## v0.9.2 — Podiums and hazards

- Added skippable podium sequences, championship standings and a visible freeze effect for snowball hits.
- Updated wildlife encounters, pickup variation, smoke screens and dropped items. Added Party sound controls.

## v0.9.1b — Race feedback

- Added targeting feedback, clearer finishes and rider switching while spectating. Updated item effects and lobby controls.
- Adjusted Daily freecam direction and improved desert rock visibility.

## v0.9.1 — Fifty circuits

- Expanded the Party catalogue to 50 circuits, with more hairpins, gaps and drops. Added a Party entry point to Daily Challenge.

## v0.9.0d — Circuit racing

- Replaced long single descents in Party with multi-lap circuits. Introduced 14 courses and revised throwable targeting.

## v0.9.0c — Choose who hosts

**Friends beta · Party Mode**

- **Cloud Hosted** runs the race on the Singapore server. Another rider takes over the lobby if the creator leaves.
- **Player Hosted** runs the race in a browser worker and connects friends through WebRTC. An eight-bike simulation helps set the room capacity. The maximum is eight riders.
- Added direct connection indicators, link retries and a switch to Cloud that keeps the lobby code, riders and settings. Direct connections can fail on restrictive networks.
- Added a 15-second grace period for temporary host disconnections. Leaving explicitly ends a player-hosted party. Closing or reloading the host tab loses the running simulation.
- Added local movement prediction, buffered motion for other riders and quicker steering updates. The race authority still decides collisions and finishing order.
- Added a loading screen, graphics warm-up, lower-cost scenery and bikes, and adaptive rendering. Fixed the finished rider appearing on top of the rider being spectated.
- Added an **F3** performance overlay, also available under Controls. It shows FPS, ping, jitter, race ticks, position updates and corrections. Added anonymous performance summaries and separate casual results for player-hosted races.
- Eight-client tests completed in both modes. Rendering performance still varies by device. Touch emulation and same-machine WebRTC tests leave real phones and different carrier networks to be tested.

## v0.9.0b — Hazards, recovery and online rooms

**Friends beta · Party Mode**

- Opened Party Mode at its own address with a Singapore race server and separate Party data storage. The daily game kept its existing address and leaderboard.
- Extended the race limit from three to five minutes. The clock shows time remaining in the final minute and a large countdown for the last ten seconds.
- Timed hazards around riders approaching a crossing. A close pack shares one event. A later group can trigger another after a ten-second clear window.
- Revised crash framing at cliffs and preserved riders’ jersey colours during falls.
- Added network payload and hazard tests. Mayhem includes pickup items such as mud balls, snowballs, oil and smoke.

## v0.9.0 — First multiplayer races

**Local playtest · Party Mode**

- Introduced private rooms for **2–8 riders** with room codes, invite links, QR codes, ready checks, room locking and spectators.
- Joined three existing trails into each longer single-route course. Fourteen courses opened for testing. Seven additional designs remained reserved.
- Switched multiplayer scoring to finish order. Recoveries remain available. The race continues when a rider opens the menu, with no individual restart.
- Added single races, random selection, rider voting, preset championships and saved custom playlists. Championship points run from 15 for first to 1 for eighth. A DNF scores zero.
- Added Clean, Contact, Brawl and Mayhem rules, plus optional hazards. Riders can kick in Brawl and Mayhem, and throw or drop pickups in Mayhem.
- Added ghosting for stopped riders and recovery protection. A vote to end opens after the first finish or 90 seconds and requires 70% of connected competitors, rounded up.
- Added look-back, touch controls, individual rider colours, party stats, results and championship standings.

## v0.8.0 — DailyDownhill becomes Downhill Divide

**Public beta · Daily Challenge**

- Introduced the Downhill Divide name, double-D mark, red and blue identity, and refreshed desktop and mobile menus. Updated the jersey and helmet artwork.
- Added interactive trail previews so players can watch either route from the map.
- Added result cards and a combined share action for the image, result text and replay link on supported devices. Kept a separate copy-link option.
- Added short replay IDs so a shared ride can survive a later personal best. Retained support for older encoded replay links.
- Added account transfer between the old and new sites and preserved existing player progress. Kept the same daily race rules through the rebrand.
- Follow-up website work updated search pages, social previews, guides and a selection of 20 practice mountains for the new name.

## v0.7.4 — Fair finishes and easier navigation

**Public beta · Daily Challenge**

- Drops over **8.5 m** cause a fall even with a clean two-wheel landing. The finish line counts as touchdown for that check. An airborne finish must occur within **1.6 seconds** of the current takeoff.
- Added biome and difficulty filters, route comparisons, favourites and recently ridden mountains. Added Change Map after a finish.
- Made Escape pause mid-run and Tab open rankings from pause or results. Improved turn warnings and spacing between shortcut labels.
- Added fullscreen from pause, independent portrait and landscape control layouts, and saved sound and camera preferences. Reduced accidental text selection on touch controls.
- Added replay reporting from the leaderboard and an in-game overview of changes.
- Follow-up work on the DailyDownhill site added search landing pages, guides, share previews, a sitemap and featured practice links.

## v0.7.3 — Mobile riding and coaching

**Public beta · Daily Challenge**

- Added a configurable touch steering pad, auto-pedal with a pedal indicator, active-control highlights and adjustable touch placement, size and opacity.
- Expanded keyboard remapping, steering sensitivity settings and replay input displays.
- Added a beginner tutorial and optional tips tied to the actual mistake, including gap speed and front- or rear-wheel landings. Tips leave the rider in control.
- The controls release used the same 100-mountain rotation as public v0.7.2. Earlier map prototypes also used the v0.7.3 label.

## v0.7.2 — The 100-mountain red and blue rotation

**Public beta · Daily Challenge**

- Replaced the previous daily rotation with **100 mountains and 200 routes**. The first ten came from the Timber playtest. The other 90 combined sections from different mountains with new connections, lengths and directions.
- The new lines contained **182 full hairpins**. Seven mountains included triple switchbacks. Both routes used equal riding resistance.
- Added a numbered mountain catalogue, practice selection and reference rides for both lines. Only the current UTC daily race counted toward the live board.
- The 200 scripted reference rides took 23.467–32.790 seconds. The largest difference between paired reference runs was 0.616 seconds. Players could still find faster lines.
- Adopted the wide timber finish gantry and gradual wooden wall transitions from v0.7.2b. Cleaned up trail lines extending past the finish.
- The release used the dd-10 ruleset. Earlier experimental course recordings can require their original standalone builds.

## v0.7.2b — A shared finish straight

**Local playtest · Daily Challenge**

- Replaced the circular finish from the first v0.7.2 test with a 27 m timber gantry. Both routes cross the painted line before their centre lines meet.
- Timed the crossing between simulation ticks and eased riders onto and off wooden walls over roughly 19–24 m.

## v0.7.2 playtest — Terrain and shortcut balance

**Local playtest · Daily Challenge**

- Matched trail colour to the biome. Red and blue remained on the minimap and trackside markers. Smoothed the start and finish terrain.
- Flattened tabletop decks and shortened some roller groups to leave more landing space.
- Made mud slow the bike and dull steering. A direct rock-pile strike above 54 km/h could unseat the rider. Glancing contact cost less speed.
- Reduced tyre grip on steep off-trail faces and used rocks and rails to discourage large cuts while keeping alternate lines possible.
- Tested a circular finish to equalize approaches. It was retired in v0.7.2b.

## v0.7.1 — Landing space and drift scoring

**Local playtest · Daily Challenge**

- Moved tabletops onto straights. Reserved at least 7 m before step-downs, 8 m before gap jumps and 5 m of run-out after designed landings.
- Added automatic takeoff at speed over crests and rollers, a long 180° bend, separated bridge and wall sections, and 55° wooden wall rides with a lower dirt line.
- Added course banners and poles. Improved how riders read takeoffs and approaches.
- Awarded 100 points for a clean gap, 150 for a precise step landing, 200 for a sustained wall ride and up to 250 for a controlled drift. Time remained the ranking criterion.

## Timber — Ten experimental mountains

**Local playtest · Daily Challenge**

- Replaced the permanent road-versus-shortcut distinction with **Red Route (RR)** and **Blue Route (BR)**. Mixed widths, jumps and technical sections across both sides.
- Tested equal resistance, steep switchbacks, rollers, tabletops, taller step-downs, gaps, rock and mud piles, wooden bridges and banked walls.
- Added Watch RR and Watch BR reference rides, replay seeking and ghosts for studying each mountain.

## v0.7.0 — Mountains that double back

**Public beta · Daily Challenge**

- Introduced 112 two-route course plans drawn from 30 valley and 30 ridge layouts. Routes could now double back, with elevation changes, banking, jumps and hairpins.
- Made progress tracking, turn signs, recovery and ghost splits follow actual course geometry.
- Tested 224 clean reference rides. The shorter route led by 10–29 milliseconds in those tests. The later Timber series replaced this balancing approach.

## v0.6.1 — Better impacts and recovery

**Public beta · Daily Challenge**

- Varied the side and names of the two forks. Preserved Ashfall during this rotation change.
- Made low-speed impacts stop or redirect the bike. Smaller stones affected the wheels and harder hits could throw the rider.
- Moved recovery uphill to clearer ground with room to steer and accelerate before another obstacle.
- Added local ride history for up to 20 finishes per mountain, replay comparisons, ghost racing and Freecam mouse sensitivity.
- Separated rankings for the changed courses while keeping older replay playback and counting each completed day once toward career progress.

## v0.6.0 — First numbered public beta

**Public beta · Daily Challenge**

- Added public beta labels, custom usernames, profile recovery codes and persistent career progress.
- Awarded **100 XP** for the first verified finish on each daily mountain. Every **500 XP** gained a level. Faster attempts improved the record without awarding the same day twice.
- Added an in-game feedback form with version, mountain, route and difficulty context.
- Improved braking warnings, charge-sensitive jump cues and ghost splits. Added operational checks and limits for the hosted game.

## Prototype v5 — Seven landscapes and a calendar

**Local development · DailyDownhill**

- Added pine forest, desert canyon, snowy mountain, autumn forest, volcanic slopes, tropical jungle and highlands. Shared handling rules kept the terrain fair.
- Opened the previous 100 UTC dates for practice. Added a guided lesson, rendering and sound settings, weekly results and streaks.
- Added leaderboard ghosts, replay links, timeline seeking and playback speeds from 0.5× to 2×. Added verification retries and a short midnight submission grace period.
- Refined rider posture, suspension, dust, skid marks, landings and crash animation.

## Prototype v4 — Braking starts to matter

**Local development · DailyDownhill**

- Added two switchbacks to the packed route, an exposed turn and tight reversal on the shortcut, and rock-lined landings.
- Added amber chevrons and speed advisories. Expanded simulation tests to compare braking and rear-wheel slides with full-throttle steering.

## Prototype v3 — The forest shortcut

**Local development · DailyDownhill**

- Integrated the shortcut into the forest terrain. Added two stream gullies, a local drop-off, marked takeoffs and jump markers on the route map.

## Prototype v2 — Two competing routes

**Local development · DailyDownhill**

- Replaced the three frequently intersecting lines with a wide packed-mud road and a narrow cliff shortcut that met again near the finish.
- Targeted clean rides of 20–35 seconds and a 10–30 millisecond advantage for a well-ridden shortcut in scripted tests.

## First playable build — DailyDownhill

**Unnumbered prototype · DailyDownhill**

- Built a browser downhill time trial with a shared UTC mountain, three trail choices, off-trail riding and a timed finish gate.
- Added pedalling, independent brakes, reversing, sliding, charged jumps, airborne pitch and rolls, crash recovery and restart.
- Added chase, mouse orbit and helmet views, personal ghosts, local records, practice mountains and early touch and gamepad support.
- Included an optional Go server and replay-based verification. Elapsed time set the ranking and trick scores travelled with the ride.

## Build history notes

**Archive guide · Version labels**

- No v0.0.1 tag was found. The earliest source identifies its simulation as dd-1. Prototype v2 through v5 follow the saved filenames. The v6 and v7 folders correspond to public v0.6.0 and v0.6.1.
- **v0.7.3 map candidate (dd-7)** expanded ten Timber maps to 100. **v0.7.4 map candidate (dd-8)** introduced more varied curves and 169 full hairpins. **v0.7.5 map candidate (dd-9)** recombined sections from the original ten mountains.
- The revised catalogue shipped under **v0.7.2 (dd-10)**. The later controls and quality-of-life releases reused v0.7.3 and v0.7.4. The saved v0.7.5 candidate is included here without treating it as a separate public release.
- Sources include the saved DailyDownhill READMEs, Timber playtest notes, version constants, in-game release screens, Party documentation and recorded release history. This is a feature history rather than a commit-by-commit log.

---

## v0.10.0 — Rider customization and new terrain

**Roadmap as of 28 December 2026 · Daily Challenge first**

- **Rider and bike customization.** Give players a way to personalize their riding kit and bicycle. Jerseys, helmets and bike finishes are candidates. Cosmetics should leave handling, speed and collision shapes unchanged.
- **Achievements and unlocks.** Build on existing XP and levels with milestones and cosmetic rewards. The reward list, unlock thresholds and treatment of past achievements are still open.
- **Three proposed biomes.** Explore downhill city streets, a hillside village and a fort or ruined settlement. Start with two-line daily mountains. Party courses would come later.
- **Tunnels.** Introduce short, darker stretches where riders need to read the road in reduced light. Keep the path and exits visible.
- **Ducking.** Lower the rider under obstacles and trade a small acceleration gain for harder steering. C is proposed for Daily Challenge. Party already uses C to look back.
- **Still undecided.** Final bindings, mobile controls, tuning and map count. No v0.10.0 release build was available to verify.
