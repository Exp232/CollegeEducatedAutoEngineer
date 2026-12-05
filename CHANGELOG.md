# Changelog

## 1.7.7

- **Manual driving is left alone.** A report said the engineer sometimes "pulled the throttle back to be more efficient" while a locomotive was driven by hand, usually under about 9 mph. The game keeps the engineer attached to a locomotive you drive yourself (it only sets `Run` to false), so every per-frame hook of this mod kept running. Three things reached the player's controls or the locomotive's behaviour:
  - **Slip guard in manual driving** (`SlipGuardManual`) was on by default: below the ceiling it works out from the wheels' grip, it wrote the player's throttle down (and sanded). It is now **off by default**, and the saved value is reset to off once (`SettingsVersion` 9). Switch it on in the settings window to have it back.
  - **Shorter cutoff** also shortened the cutoff of steam locomotives MU'd behind a hand-driven lead, because the game asks the same method for an MU locomotive's reverser. The tuning blends in between 5 and 10 mph, which fits the report, and reads as less power for the same throttle. It now only applies where an engineer is driving the locomotive (or the lead it is MU'd to); otherwise the game's own cutoff stands.
  - **The throttle glider** went on easing the lever toward the engineer's last target for up to 1.5 s after the player took over. It now stops the moment the engineer is off duty. The hill-start spool-up also checks that the engineer is running.
- Unchanged and not touching the controls: the stall guard and the direction-change pause already stood down in manual driving, and the rollout-controller filters only run inside the engineer's own speed loop. The physics options (starting resistance, realistic fuel use, time-warp fuel) apply to every train, hand-driven or not, as before; they never move a lever.

## 1.7.6

- **Water stop leaves Train Orders alone.** While QbanRambo's Train Orders is running an engine's orders, the water stop no longer takes it over. At Bryson it had pulled a light engine that Train Orders was taking to refuel off to the water column and then put it back on Road orders, in the middle of Train Orders' refuel. Train Orders' own refuel orders take the water instead. The check reads Train Orders' orders from the locomotive (no dependency on the mod), and the log says once per engine that it is leaving it to Train Orders.

## 1.7.5

- **Checked against the updated Wheelslip Prototype (0.9.8, re-released for 0.6.3 build 26740326).** Every Wheelslip member this mod reflects (sand runtime and request key, settings fields, weather coefficient, rail grip, burn grip, the wagon and locomotive brake law) is still there, so sanding, the slip guard's adhesion figures and the car lock guard work again on 0.6.3. The 1.7.2 check picks it up by itself: Player.log says "Wheelslip Prototype is running". No code change; the README and notes no longer say Wheelslip cannot run on 0.6.3.

## 1.7.4

- **New for 0.6.3: waypoint and station stops hold without an emergency application** ("Hold stops without emergency", on). 0.6.3 sends every train that reaches its stop mark still rolling to the game's stop-and-hold step, which puts the train brake handle at its end, a 90 psi reduction and so an emergency application. In the 1.7.3 log both waypoint arrivals (at 0.7 to 0.9 mph, 0.8 m short of the mark) ended in emergency. The engineer's own writes in that step are now capped at a full service application (the train brake's maximum effective set, about 26 psi on a charged train), which holds a standing train just as well. The player's brake handle, the speed loop and the game's emergency stop for a stop target overrun by 3 m are unchanged. Settings window toggle under Braking (`StopHoldFullService`).
- The 1.7.3 fix showed in the same log: two 0 mph orders at 1.5 to 1.7 mph were stopped with a 20 to 25 psi service application, not emergency.

## 1.7.3

- **Fix for 0.6.3: no emergency application for a stop order at speed.** 0.6.3 hands a moving train whose order is 0 mph, or the other direction, to a new "stop and hold" step that puts the train brake handle at its end (a 90 psi reduction, which is an emergency application) and the locomotive brake on full. It is meant for a train creeping past its stop mark, but in the 1.7.1 log a 0 mph order at 36 mph went straight into emergency. Now only that stop-mark case (a stop target within 1 m, or passed) goes to the game's step. A speed order of 0 or a change of direction is stopped by the speed loop with a service application, as on 0.6.2, and the direction stop, its gentle brake limit and the car wheel lock cap work again. 1.7.1 only covered a train with no targets at all; this one had a track speed target 390 m ahead, so it was not covered. The game's own emergency stop for a stop target overrun by 3 m is unchanged.

## 1.7.2

- **Wheelslip Prototype not running on 0.6.3.** Wheelslip Prototype 0.9.8 only runs on game 0.6.2 build 26335745. On 0.6.3 it logs "Wheelslip INACTIVE: unsupported Railroader.dll" and puts in none of its patches, but its assembly stays loaded. So this mod took it as present: it sent sand requests nobody acted on, put in the car lock guard, and capped the train brake against a lock law that was not running. Now the mod checks that Wheelslip has patches of its own in before using it. Loaded but not running means no sanding, no car lock guard, and the slip guard on the game's own adhesion, with one Player.log line saying so. Nothing changes where Wheelslip runs (0.6.2). Wheelslip itself needs an update from its author for 0.6.3.

## 1.7.1

Brought up to date with Railroader 0.6.3 (experimental). Still runs on 0.6.2; no change to the defaults.

- **Fix for 0.6.3: the direction stop works again.** 0.6.3 makes the game's engineer drop out of its speed loop the moment a moving train is told to stop or to go the other way, and stop it with the train brake and the locomotive brake both at full. That skipped this mod's direction stop (train brake only, the gentle 0.15 brake limit and the car wheel lock cap all work through the speed loop). While that stop is under way (2 mph and up, enough cars behind, still slowing) the speed loop now keeps the stop as before; under 2 mph, for a light engine, or when the stop is handed back, the game's new full stop finishes it. Stops at a waypoint, station or signal are left to the game, including its new fix for creeping past a stop mark.
- **Planner weights:** 0.6.3 limits the controller's undershoot margin to a share of the target speed as well as a fixed figure; the margin scale (`PlanUndershootDeadbandScale`, 1 by default) now applies to both.
- Checked every game method and field the mod uses against 0.6.3: all present with the same signatures, so every feature loads. README and notes say 0.6.3.

## 1.7.0

Code and documentation clean-up (no change to the defaults).

- **Fix: the stall guard could take over a locomotive driven by hand.** The game keeps a locomotive's auto engineer enabled while it is off duty, so the stall guard's per-frame check also ran under manual control: holding the throttle at half or more on a train that would not move (for the stall time) latched it, which shut the throttle and applied the brakes on the player's train. It now only acts while the engineer is on duty, and taking over by hand ends a hold.
- **Settings window:** the slip guard, slip guard in manual driving, sanding and car wheel lock options have their own section ("Wheel slip, sand and car brakes"), with notes that say what they do now; "Diesels start in notch 1" moved to the Throttle section; "Sand when slipping" is now "Sanding".
- **Logs:** the car lock guard's one-time Player.log line now gives the figure that set the cap (how far past its lock line a full application would take the worst car) instead of the current ratio, which read 0.00.
- **Code:** one shared reader for the planner's target list (it was looked up separately in ten classes); the throttle smoothing state is `ThrottleState` (it was `PidInfo`, named after the PID speed loop 0.6.0 removed); duplicate look-ahead check in the brake tap limit merged; unused members removed (`WagonLock.Isolated`, `WagonLock.LastRatio`, a start time in the notch-1 start, `TrainLights.IsBaggage`); comments and class summaries brought up to date (no more references to the PID loop or the removed brake fix).
- **README** rewritten to describe the mod as it is: the old "Brake fix" section and the brake bleed-down release (both removed with the PID loop) are gone, the wheel slip, sand and car brake features have their own section, and the settings window and `Settings.xml`-only lists are current. CLAUDE.md describes the full command filter order, the manual-driving rule and the shared helpers.

## 1.6.7

- **The waypoint stop hold only covers the slack case, 1 to 1.5 m from the stop.** A user on 1.6.4 reported trains stopping and holding about a foot from the waypoint, holding up a passenger train. From 1.6.2 the hold made a standing train's target speed 0 anywhere within 1.5 m of a stop target (including one up to 5 m behind it), which also overrode the game inside 1 m. It now acts only between 1 m and 1.5 m, after the train has arrived (1.6.6): inside 1 m the game's own rules apply exactly as stock, and a new short waypoint is driven to as normal.

## 1.6.6

- **Fix: a waypoint set a few feet away was never run to (1.6.2 to 1.6.5).** The 1.6.2 fix for the stop-start loop at a waypoint held a standing train at any stop target within 1.5 m, so a short spotting move (in a user's log, a waypoint set 4 ft ahead) counted as already done and the engineer did not move. The hold now applies only to a stop the train has arrived at (been within the game's own 1 m of) and has stood at since; a new target shows as a jump in distance and is driven to as normal. The loop fix itself is unchanged.

## 1.6.5

- **New: "Slip guard in manual driving" option.** The game keeps a locomotive's auto engineer enabled while it is driven by hand (it only marks it off duty), so the slip guard and its sanding were also holding the throttle and sanding under manual control. That stays the default; switching the new toggle off leaves a hand-driven locomotive alone (no throttle ceiling, no sand) so the wheels can be slipped on purpose, while the engineer keeps both. Settings window toggle under the slip guard (`SlipGuardManual`, on). Requested by a user.

## 1.6.4

- **Diesel notch-1 start: no step up while the train is getting going.** In the 1.6.3 log both EMR 1000 starts were already rolling in notch 1 (0.04 to 0.07 mph) when the 2-second step put them in notch 2, because the step only asked whether the train was still under 0.3 mph. It now steps up only while the train has gained less than 0.1 mph since the last step; a train that is gaining speed stays in notch 1 until the engineer takes over at 1 mph. In the same log the starts took 6 to 12 s to reach 2 mph with no more than one slip each, no sand used and no car locked.

## 1.6.3

- **New: diesels start in notch 1.** The game rounds a diesel's starting throttle up to a whole notch and often asks for notch 2 or 3. It now opens to notch 1, and while the train still stands it takes one more notch every 2 s, so a heavy train or one on a grade still gets going. On an upgrade at or above the hill-start grade (0.5 % by default, with "Hill start spool-up" on) the game's notch is kept, because there the locomotive has to pull the moment the brakes let go. "Diesels start in notch 1" toggle in the settings window (`DieselStartNotchOne`, on). Player.log says "Diesel start: ... starts in notch 1" the first time. The slip guard's ceiling still applies on top.

## 1.6.2

- **Fix: a train could cycle at a waypoint, stopping and restarting for the last few centimetres.** The game counts a stop target as reached once it is less than 1 m away. In the 1.6.1 log an EMR 1000 in Waypoint mode stopped with the waypoint 0.99 m ahead; coupler slack eased it back to 1.02 m, the game started it again (stop blast, brakes off, throttle up), and with the slip guard's starting throttle (about 0.25) it crept just back to 0.99 m and stopped. That repeated for nearly two minutes. Before, the start-up throttle was a notch or more and the train ran well inside the line. In Waypoint and Yard mode a standing train now counts a stop target within 1.5 m as reached; the stop itself is still made to the game's 1 m (part of "Stay stopped at stop targets", which already held Road-mode stops within 2.5 m).

## 1.6.1

- **The game's starting throttle is held to the slip guard's ceiling.** Below 1 mph the game's start-up loop sets the throttle itself every tick (from `CalculateThrottleForTargetVelocityStarting`), between the slip guard's writes. In the 1.6.0 log an EMR 1200 with no sand started four times with only one or two slips each (1.5.8: nine in a row), and the throttle settled at 0.28 to 0.35; the slips that were left came from that loop putting the lever back to 0.625 for a moment over a ceiling of 0.28. That figure is now capped at the ceiling where the game works it out, so the start-up loop never asks for more than the wheels carry. No effect while there is no ceiling or with the slip guard off.

## 1.6.0

- **Slip guard: a slip lowers the ceiling for good.** The game reports a locomotive's effort clipped at what the rail carries, so the effort per throttle the guard measures can stay too low, and its ceiling too high. In the 1.5.8 log an EMR 1200 with its sand used up slipped nine times in 4 s at a standing start, the effort swinging between the slipping cap (19600 lbf) and the rail's limit (26650 lbf), while the ceiling stayed at 0.32. A slip now proves the locomotive makes more than the rail carries at that lever: at the start of each slip the figure for that speed band is raised to at least 1.1 times the limit over the lever, so each further slip takes the ceiling down by about a sixth and it does not climb back to where the wheels slipped. This matters most without sand, where holding the throttle down is all the engineer can do.
- 1.5.9 had not been deployed for that log (the game was still running 1.5.8), so the diesel one-notch floor and the steadier effort measurement of 1.5.9 come with this build too.

## 1.5.9

- **Fix: a diesel could be held below one notch and stand still.** In the 1.5.8 log the EMR 9000's third start was held at a throttle of 0.045 to 0.07 for 25 s. Below one notch (0.125) a diesel idles: it made 1800 to 3200 lbf and the train barely moved. The slip guard had learned an effort per throttle of over 500k lbf from a sample at 0.045 where the wheels were slipping (25950 lbf, the slipping cap of its 259500 lb on the drivers), which the new slip check of 1.5.8 skipped because the lever was under 0.05. Now: the slip check works at any lever; a diesel's ceiling never goes under one notch unless the wheels slip; the effort per throttle is only measured with the lever steady for 0.75 s (a diesel's effort trails its notch), a diesel's lever counts as at least one notch, and the figure is never taken above twice the locomotive's rated starting effort.
- Sand: in the same log (diesel, 14 cars, 440 tons, level track) the engineer did not sand at all; the train needed about 3,000 to 9,000 lbf against 35,000 lbf of grip, and there was no slip worth sanding for. The weather counted as wet throughout (`wet` 1), but the engineer never asked for more than the wet rail carried.

## 1.5.8

- **Sand only when it is needed.** The engineer now sands ahead of a slip in two cases only: when the train itself needs more effort than the dry rail carries (its tonnage on the grade under it, from a stand or at speed: rolling resistance, this mod's starting resistance, the grade and a slow gain of speed, against 92 % of the wheels' dry limit), or when the weather has made the rail slippery (Wheelslip's weather grip more than 5 % under the dry figure) and the engineer asks for more than it carries. On a dry rail an open throttle is no longer a reason to sand: the slip guard holds the throttle to what the wheels carry. After a slip it sands as before, and it never sands with the throttle shut. Once the reason has gone the sand stops after 4 s (was 8). `ae_*.csv` gains `reqLbf` (the effort the train needs) and `wet`.
- **Fix: diesel starts slipped every time.** At each start in the 1.5.7 log the EMR 1200 opened to about 0.5 and its effort stood at exactly 19600 lbf, the game's cap for a slipping wheelset (a tenth of the 196000 lb on its drivers), for 2 to 3 s, while the wheels' own slip flag read false most of that time. So the slip guard saw little slipping and learned the locomotive's effort per throttle from the capped figure (about 39k lbf per unit, where the diesel really makes 63k to 89k standing), which put its ceiling above what the engineer opens to. An effort at that cap now counts as a slip, the effort per throttle is not measured in the second after a slip, and a speed band takes a higher measured figure at once and lets it down slowly, so the ceiling errs low (a standing EMR 1200 should be held near 0.28 on a dry rail).

## 1.5.7

- **Fix: the direction-change pause did not happen when the train never quite stopped.** The pause wrapped the game's start-up routine, which only runs when the engineer passes through its Stopped state. With the 0.6 controller a train ordered the other way while still rolling stays in its Running state, and the controller flips the reverser and opens the throttle as the speed passes through zero: in the 1.5.6 log the train went from 0.45 mph forward straight to throttle in reverse, with the car brakes still applied. The pause now also works on the controller's path: below 2 mph, while the order runs against the way the train last moved, the throttle is closed and the locomotive brake held until the train has stood for the pause time (3 s by default), with the stop blast once it stands. Player.log says "stops and stands ... (rollout path)" the first time.
- **Fix: sand kept flowing into a brake application.** The sand request only went off after the train had asked for little effort for 8 s, plus a 6 s hold, so in the 1.5.6 log the sand ran for about 16 s into each stop. With the throttle shut (coasting or braking) the sand now goes off at once.
- Car wheel lock: in the 1.5.6 log no car locked in either stop (worst car at 0.68 of its lock line), so the 1.5.6 fix holds.

## 1.5.6

- **Fix: cars locked because Wheelslip's lock law also ran for calls that only plan or measure braking.** Wheelslip Prototype applies its wagon (and locomotive) brake lock law in a postfix on `Car.CalculateBrakingForce` and keeps the lock from one call to the next, so every caller moves a car's lock state, not just the physics. The game's auto engineer asks that method for each car at a full application when it works out the braking it has (`CalculateTotalAvailableBrakingAtSpeed`), and its brake pressure simulator asks it for pressures it is only trying. A full application is past the lock line, so the planning alone locked the cars, and a lock only lets go once the real force falls under 0.8 of the line. That was the car slip below 5 mph with the game's own braking. With the car wheel lock guard on, Wheelslip's law now runs only inside the physics (`IntegrationSet.CalculateRetardingForce`); every other caller gets the game's own brake force and leaves the lock state alone. Player.log says so once the auto engineer first runs ("Wheelslip's brake lock law now runs only for the physics").
- **Fix: the car lock guard caused locks itself (1.5.1 to 1.5.5).** It measured each car by calling `Car.CalculateBrakingForce(1, speed)` twice a second, which went through the same postfix: it locked every car and read back the sliding force, so its ratio was meaningless (about half the cylinder fraction, the 0.24 seen in the 1.5.4 and 1.5.5 logs). It now works the force out from the game's formula itself (brake force curve, nominal force, condition) without calling the method. The `lockGain` correction of 1.5.5 was compensating for that and is removed, with its log column.
- **The car lock guard also applies to the direction stop.** The direction stop brakes with the train brake (handle 0.15) and returned before the guard ran; in the 1.5.5 log both stops from 18 and 23 mph locked 13 cars that way. The guard now caps and eases that application too. The stall guard's full application is left alone.

## 1.5.5

- **Fix: no slip guard on a start whose effort per throttle was learned at speed.** In the 1.5.4 log the engine backed away from a stop and slipped for 65 s, from a standstill to 20 mph, with the ceiling at 1.0 throughout. The guard's effort per unit of throttle (`k`) was a single figure that last tracked the train at 35 mph, where the effort is about a third of the standing figure (11k lbf per throttle against 34k), so the ceiling worked out above 1 and was never applied. The figure is now kept per speed band (under 2.5, 2.5 to 8, 8 to 16, over 16 mph); a band that has not been measured uses the nearest slower one (a larger figure, so the ceiling errs low), and with none the guard has no figure and, if the wheels slip, closes the throttle until they grip and then measures it.
- **Car wheel lock below 5 mph: the estimate is corrected from Wheelslip's own lock flag.** In the same log the estimate put the cars at 0.25 of their lock line with the cylinders at 0.45 (7 mph and down to a stop), yet Wheelslip had 13 of the 15 cars flagged locked, so the estimate is too low by a factor of 4 or more. The guard now raises a correction (`lockGain`, up to 12) while two or more cars are flagged locked with their cylinders over 0.15, scales the ratio and the handle cap by it, and lets it down slowly (0.5 % a second) while none are. Only cars with the cylinders over 0.15 count, because the flag keeps its last value when a car is not braking. `ae_*.csv` gains `lockGain`; if it climbs well above 1 the estimate's grip or brake figures differ from Wheelslip's and the next log will show by how much.

## 1.5.4

- **Fix: the car lock guard of 1.5.3 treated Wheelslip's lock flag as always true.** In the 1.5.3 log 13 of 15 cars read as locked while accelerating with the brakes off (the flag is only rewritten while a car is braking, so an old "1" stays), which made the guard's ratio 1.0 the whole run. The flag is now only counted (`carsLocked`) for a car whose brake is on, and no longer drives the guard.
- **The train brake handle is capped before it is applied.** That log also showed why holding after the fact cannot work: one service step (handle 0.15, a 13.5 psi reduction) took the car cylinders to 46 psi (0.65 of full) at 27 mph, far past a lock line that Wheelslip's wet-rail grip puts near a fifth of that for light cars, and the train slid down to a stop at about half the retardation. The guard now works out for the worst car the handle whose cylinders stay under 70 % of its lock line at the slowest speed the law locks at (where the brake-force curve is highest), and cuts a larger request to that handle (about 4.3 cylinder fractions per unit of handle, learned as the train brakes). If the cylinders are already past 95 % of the line the handle is eased back as before.

## 1.5.3

- **Car brake lock guard reads the lock itself.** Wheelslip writes `wheelslip.wagonbrake.v1` on every car it has locked; the guard now counts those cars and treats any lock as past the line (the train brake is eased off) whatever its own estimate says. It also acts earlier: the train brake is held from 70 % of a car's lock line (was 85 %), eased off from 95 % (was 105 %), and the brake-force curve is read 2.5 m/s under the current speed (was 1.5) so the rise toward a stop is allowed for sooner. `ae_*.csv` gains `carsLocked`.
- **Stall guard acts sooner on a slipped start.** A train that slipped in the last 6 s and now rolls back is declared stalled at 0.2 mph back (was 0.5); a rollback with no slip is declared at 0.4 mph (was 0.5). In the 20:22 session the slip guard shut the throttle on a 1.7 % start that the locomotive cannot make (about 28k lbf of grade against 25k with sand), and the declaration came 4 s after the first slip.

## 1.5.2

- **Fix: the slip guard stayed put while the rail under it got worse.** In the 1.5.1 log the standing start slipped for 11 s with the ceiling stuck at 0.43: burn marks the engine had made on the rail at that spot cut the wheels' limit from 17.2k to 12.4k lbf, but while slipping the guard aimed at the game's recovery level (0.09 times the drivers' weight), which is about the same as the limit, so it never went lower. While slipping it now aims at the lower of that level and 0.85 of the margin level of the current limit.
- **Less sand at speed.** In that log the sand ran for the whole 16 to 25 mph run at full throttle (about 1.2 lb/s). It went down because the request (effort per throttle times the throttle asked for) was over the dry limit, which at 16 to 22 mph it is by 5 to 15 %. Below 8 mph nothing changes (sand as soon as the request passes dry rail). From 8 mph the sand goes down only after a slip, or when the request is more than 15 % past the dry limit; the slip guard holds the throttle to the dry limit the rest of the time. The after-slip tail shortens from 15 s to 6 s as the speed goes from 8 to 16 mph.

## 1.5.1

- **New: the engineer no longer locks the cars' wheels when it brakes (Wheelslip Prototype's wagon brakes).** Wheelslip locks a car's wheels when its braking force is more than 1.02 times the car's weight times the rail's friction coefficient; the force is the cylinder fraction times the car's brake rating times the game's brake-force curve, which rises as the train slows, so a train braked down to 5 mph and below crossed the line on the way to a stop and slid. The mod now works the line out for every car (the car's own `CalculateBrakingForce`, Wheelslip's weather adhesion and rail grip) and, once the worst car's cylinders reach 85 % of it, stops applying the train brake further; above 105 % it eases the brake off. The brake force curve is read at 1.5 m/s under the current speed so the rise toward a stop is allowed for. Setting `WagonLockGuard` (window: "Avoid car wheel lock"); it does nothing without Wheelslip Prototype or with its wagon brakes off.
- **Fix: the slip guard's recovery level.** A slipping wheelset gets an absolute friction cap of 0.1 (times its adhesive weight) until its effort falls under it. The guard used a tenth of the whole limit, which was far too low. It now brings the throttle to 0.09 times the summed adhesive weight divided by the effort per throttle.
- `ae_*.csv` gains `lockRatio`: the worst car's cylinders as a fraction of its lock line (1 = locks).

## 1.5.0

- **The slip guard works from the adhesion limit instead of remembering a throttle.** The 1.4.3 log showed why remembering fails: the limit it learned at a crawl (throttle 0.40) was far too low at 15 mph, where the same wheels slipped only at 0.75 to 1.0, because the effort a throttle setting makes falls with speed. The wheels slip when a wheelset's tractive effort is more than its weight on the drivers times the friction coefficient (`DriverWheelState.UpdateWheelslip`). The mod now works that limit out each tick: for every wheelset the adhesive weight times the coefficient, which is the game's curve `7.5/(km/h + 44) + 0.161`, then (with Wheelslip Prototype) the lower of that and Wheelslip's weather adhesion, plus its sand bonus while sanding, times its rail wear and burn-mark grip. The effort per unit of throttle (`k`) is measured as the train runs, and the throttle is held to `0.92 * limit / k` (`SlipMargin`, Settings.xml). The ceiling needs no slip to learn it, falls on a wet rail and rises by itself with speed.
- **If the wheels slip anyway** (the rail turned slick, a burn mark), the throttle comes down to what a tenth of the limit allows, the level at which the game lets the wheels grip again, quickly at a crawl and gently at speed, then climbs back to the ceiling at 0.15 per second after a 0.8 s hold (2 s at speed). The slip log line now shows the effort and the limit in lbf.
- **Sand is used when the train needs it.** The engineer sands when what the controller asks for (effort per throttle times its requested throttle) is more than dry rail carries and the sand would help, so a heavy start on a grade is sanded from the first second, with no slip first. It stops 8 s after the request has fallen to three quarters of the dry limit, and stays on for 15 s after any slip; while the stall guard holds the train it is off. A light train on a level, where the request is under the limit, uses no sand. With sand down the ceiling is worked out with the sand bonus.
- `ae_*.csv` gains `adhLbf` (the dry adhesion limit) and `effLbf` (the tractive effort) beside `slip`, `slipCeil`, `sandOn` and `sandLb`.

## 1.4.3

- **Fix: the sand stopped only after the stall guard let go.** While the stall guard is latched (the train held with the brakes) the sand request is now switched off at once, and the slip guard's limit is dropped.
- **The slip guard eases off at speed instead of slamming the throttle shut.** A slip must last 0.1 s at a crawl and up to 0.8 s from 15 mph before the guard acts, so a brief slip at speed is let go. The first cut is all of the throttle under 3 mph, falling to a tenth of the lever from 15 mph, and the ceiling then comes down at 4 per second at a crawl and 0.25 per second from 15 mph until the wheels grip. After the slip stops it waits 0.8 s (2 s from 15 mph) before the throttle comes back.
- **Sanding lasts longer.** The engineer now sands while the wheels slip, for 15 s after the last slip, and for as long as the throttle is climbing back to the limit, then 6 s more. The speed it sands up to is 25 mph (`SlipSandMaxMph`, it was 15; the settings version is 8 and the saved value is reset once).

## 1.4.2

- **Slip guard tests its limit less often.** The 1.4.1 test log (EMR 10, 835 t on a 1.3% grade) held the throttle at 0.47 and the train accelerated steadily, but every 20 s the limit was lifted at 0.1 per second, the wheels slipped again at about 0.53, and the tractive effort dropped for about 4 s (16 000 lbf to 12 000 and under). Now a slip that happens while the limit is being tested keeps the limit as it was and doubles the wait before the next test (20, 40, 80, up to 120 s); the wait starts over when the train has gained 4 mph since the last slip, or the limit is gone. A tested limit opens at 0.03 per second (it was 0.1). A slip at or under the limit still lowers it to 85%.
- **The engineer keeps sanding for 12 s after the last slip** (it was 4 s), so the limit is tested while the sand is down.
- The game log lists each slip (first 12 per engineer) with the throttle, speed, limit and the wait before the next test.
- `ae_*.csv` has four new columns: `slip` (a driver wheelset slips), `slipCeil` (the throttle ceiling, 1 = none), `sandOn` (the sand request is on) and `sandLb` (sand left, Wheelslip Prototype).

## 1.4.1

- **Testing button: "Fill sand tank (selected locomotive)"** in the settings window's Diagnostics and testing section, shown only when Wheelslip Prototype is installed. It sets the selected locomotive's stored sand to the capacity of its Wheelslip sand profile, so sanding can be tested without delivering sand. The result is logged.

## 1.4.0

- **New: slip guard** (`SlipGuard`, on by default; toggle in the settings window). When a driver wheelset of the engineer's locomotive slips (the game's own slip state, so it works with or without Wheelslip Prototype), the throttle is closed at once. Once the wheels grip again it opens back up slowly (0.15 per second after 0.8 s) to a limit of 85% of the level that slipped, and the limit is lifted after 20 s without slipping. The game only gives a slipping wheelset a tenth of its adhesion, so an engineer that kept the lever where it was kept spinning. The limit is applied to the controller's command and to the glider, and it is dropped above 30 mph (`SlipGuardMaxMph`, Settings.xml). Only the lead locomotive's wheels are watched.
- **New: the engineer sands when the wheels slip** (`SlipSand`, on by default; toggle in the settings window). With Wheelslip Prototype installed and its "Include AutoEngineer" option on, the engineer switches the locomotive's sand request on while the wheels slip at up to 15 mph (`SlipSandMaxMph`, Settings.xml) and the locomotive has sand, and off again 4 s after the slip stops, when the sand runs out or the train goes faster. A request the player had already switched on is left alone. GP9 and SD7 have Wheelslip's own automatic sanding and are left to it. The game log says once when Wheelslip is found, when sanding starts and when the sand is empty.

## 1.3.11

- **Marker lamp on a car's front end: `MarkerFrontLampTurns` is 3, not 2.** In the 1.3.10 test a backwards caboose with the half turn (position 0) still showed green, and one quarter turn on from there was red. A lamp at a car's front end now uses `MarkerRedPosition` + 3 quarter turns (position 1 with the default 2). Settings.xml only; 0 gives the old behaviour (every lamp at `MarkerRedPosition`).

## 1.3.10

- **Test build: marker lamp red on a caboose that trails backwards.** zulu354 found that red at position 2 works on the engine and the caboose as long as they point the right way, and that a caboose run behind the train without being turned shows green. The red lamp is the one at the car's trailing end; on a turned car that is the lamp at its front (F) end, which faces the other way to the lamp at its rear (R) end, so the same position showed another colour. A lamp at the car's front end now uses `MarkerRedPosition` plus `MarkerFrontLampTurns` quarter turns (2 by default, a half turn; `Settings.xml` only; 0 gives the old behaviour). The game log line now shows the position used for the rear lamp.

## 1.3.9

- Settings version 7: on first load after updating, the settings added in 1.3.x are reset once to their defaults for everyone (direction change pause 3 s, blast before reversing on, hill start spool-up on, hill start grade 0.5%, diesel notch guard on). Everything else is kept. Anyone who changed these deliberately will need to set them again.

## 1.3.8

- **New: diesel notch guard.** Another mod that rounds a diesel's throttle lever to the nearest notch (reported with Beeman's throttle smoothing; Koeiss) kept the locomotive in the notch it was on: the smoothing wrote a value between notches (0.275), the lever read back as the notch (0.25), the smoothing took that as someone else's change and started over every tick, so a diesel sat in notch 2 for a minute while the controller asked for notch 3 on every tick. When a diesel's lever comes back as an exact notch four times after the mod wrote a value between notches, smoothing is switched off for that locomotive and the game's own notch goes through, with one log line. The stock lever is continuous, so this does not trigger without such a mod (checked against a stock diesel log and the reported one: it locks about 1.3 s into the reported run and never in the stock one). "Diesel notch guard" toggle in the settings window (`DieselNotchGuard`, on by default); "Smooth diesel throttle" still switches diesel smoothing off for everyone.

## 1.3.7

- **Fix: the throttle lever bounced for about a second at the start of a direction-change stop.** While the train is stopped with the train brake alone (changing direction, or a speed order of 0), that stop takes over the command before the throttle smoothing sees it, so the smoothing kept its old target (full throttle) and the glider eased the lever back up toward it while the controller pulled it down: in the logs the lever read 0.38, 0.70, 0.41, 0.71 and then 0 under a brake application at 16 mph. The smoothing is now closed (target 0, not gliding) when the direction stop takes over, the same as for any braking command.

## 1.3.6

- **Everyone's `MarkerRedPosition` is set to 2 once.** 1.3.5 made 2 the default, but an existing `Settings.xml` (and the backup copy in `Documents\Railroader`) kept the 3 that older versions saved, so updating did not change it. The settings version is now 6, and a file older than that gets `MarkerRedPosition` reset to 2 the first time it is loaded, then the version is saved. If you had set it to another value on purpose (1 for a particular caboose, say), set it again in `Settings.xml` after the update; it is not reset again.

## 1.3.5

- **`MarkerRedPosition` defaults to 2 again** (it was 3 since 1.1.7). 2 is the value that shows red on the locomotives and cabooses tested in game; a fresh install with 3 could show the wrong colour on them. An existing `Settings.xml` keeps its own value, so only new installs change. If a lamp still shows the wrong colour, set `MarkerRedPosition` (0 to 3) in both the mod folder copy and the backup copy in `Documents\Railroader`.

## 1.3.4

- **Fix: the direction-change pause (1.3.3) made the game drop the engineer.** The game runs the engineer in its own scheduler, which only accepts waits made of `WaitForFixedUpdate`, nothing, or a nested routine, and the pause used `WaitForSeconds`, so the scheduler threw "AutoEngineerScheduler cannot yield on WaitForSeconds" and stopped the engineer the moment it tried to pause. The pause now waits in fixed-time steps. The stall guard's hold had the same `WaitForSeconds` and is fixed as well (it would have dropped the engineer the first time the guard latched).

## 1.3.3

- **New: direction-change pause.** When the engineer is told to run the other way, it now stands still for at least 3 seconds (brakes held, throttle closed) before it moves off, and blows the stop blast first when the stock engineer skipped it. On a heavy train the engineer could go straight from the stop into the reverse (the planner already has the new direction's targets once the train is under about 1 mph), so the stop and its blast were skipped; the game's own start-up (brake release, forward or reverse whistle, reverser) then runs unchanged. Time the train has already stood counts, so a normal stop is not stretched. "Direction change pause" slider (0 = off, `DirectionChangePauseSeconds`) and "Blast before reversing" toggle (`DirectionChangeHorn`) in the settings window. Suggested by kalnaren.
- **New: hill-start spool-up.** Starting on an upgrade, the stock engineer holds the train with the locomotive brake and only a holding throttle while the train brake releases, then lets go of the locomotive brake and only then sets the throttle it needs to start, so a locomotive that is barely strong enough is still spooling up while the train rolls back. While the engineer waits for the brakes (locomotive brake applied, reverser set, upgrade of 0.5% or more) the throttle is now raised to the start-up value the game would use the moment the brake lets go. "Hill start spool-up" toggle (`HillStartSpoolUp`; `HillStartMinGradePercent` in Settings.xml). Suggested by jackierudolph.
- Waypoint Queue's newest commits (to 2.2.0-beta-1 and after) were checked: the route-profile hook and the speed-target handling the compatibility pass relies on are unchanged.

## 1.3.2

- **Fix: errors in the game log while moving cars with the placement tool.** A car being picked up and placed has no set (no couplings) for a moment, and the train preparation, the car key dump and the doors and lamps then threw "Object reference not set" from `Car.CoupledTo` (once per run in the log). They now skip the locomotive until it is back on the track.

## 1.3.1

- **Fix: the position and G-force logging switched itself off at start-up.** The self-check looked for `Graph.GetPositionRotation(Location)`, but the game's method has an optional second parameter (`PositionAccuracy`), which is part of its signature, so the check reported the target missing and turned `LogGForces` off (and saving the settings window would have written that). The check now finds the method by its name and first parameter, and the same is done for `OpsController.ClosestAreaForGamePosition`. The meter itself was checked against a simulation of a curve, a grade and a steady acceleration: a right-hand curve at 15 m/s on a 200 m radius reads gY +0.115, a 2% grade reads gX +0.020, an acceleration of 0.5 m/s² reads gX +0.051, and standing level reads (0, 0, 1), forward and backward.

## 1.3.0

- **Logger: locomotive position and G forces.** New "Position and G forces" switch in the Diagnostics section (`LogGForces`, off). Each `ae_*.csv` row gets `posX`, `posY`, `posZ` (game coordinates, m; `posY` = elevation), `trackLoc` (the locomotive's front as a track location, as `/location` writes it), `area` (nearest ops area, refreshed every 2 s) and `gX`, `gY`, `gZ`: the felt force on the locomotive in g, on its own axes (forward toward the F end, right, up), gravity included (level and standing = 0, 0, 1). Worked out every physics tick from the speed along the track and the track tangents at both ends of the locomotive (`Graph.GetPositionRotation`), then low-pass filtered (`GForceSmoothingSeconds`, 1 s, `Settings.xml` only) to take out slack. Locomotive only. Self-check feature "Position and G-force logging".

## 1.2.5

- **Waypoint Queue compatibility: train preparation is skipped for waypoint orders.** Waypoint Queue takes over waypoint orders, releases handbrakes and connects air on coupling through its own per-waypoint options, and sets handbrakes deliberately on the cars it cuts off. With it loaded, the mod no longer releases handbrakes, connects air or closes anglecocks when a waypoint order starts; Road and Yard orders still get it. Controlled by the same `WaypointQueueCompat` option in `Settings.xml` (on). At the Waypoint Queue author's suggestion.

## 1.2.4

- **Waypoint Queue compatibility: the waypoint's speed target is left where it is.** Waypoint Queue rewrites the speed of the "Running to waypoint" / "At waypoint" target (the passing speed of a waypoint that does not stop) and finds that target again by its reason and its distance, within 10 m. The early-slowing shift for lower limits (`SpeedReductionLeadSeconds`, 10 s, about 90 m at 20 mph) moved that same target, so the distances no longer matched and the passing speed was not applied. With Waypoint Queue loaded the shift now skips the waypoint targets. `WaypointQueueCompat` in `Settings.xml` (on) turns this off. Found with the Waypoint Queue author's permission and his pointer to the AE targets.

## 1.2.3

- **Settings are backed up outside the mod folder** (requested on Discord). Every time they are saved, a copy of `Settings.xml` goes to `Documents\Railroader\CollegeEducatedAutoEngineer-Settings.xml`. When the mod starts and the mod folder has no `Settings.xml` (a mod manager replaced the whole folder on an update), the copy is restored first. To reset to defaults, delete both files.
- **New option `SmoothDieselThrottle`** (on; a toggle "Smooth diesel throttle" in the settings window). Switch it off when another mod already smooths the diesel notch stepping, such as Rex's Toolbox for MOW: the two filters in series can leave the lever lagging the controller's request so that the engineer never notches up. With it off the controller's own notch goes through on diesels; steam locomotives are unchanged.

## 1.2.2

- **The observation car's headlight now follows the game's headlight calls at once.** It used to be set every half second from the train's speed, so it went bright a moment after the tender lamp would have. While the observation car stands in for the locomotive headlight, the game's own "bright" and "dim" calls are passed on to the observation car as they happen.

## 1.2.1

- **Fix: the tender headlight came back on while backing.** The game re-lights the locomotive headlight on nearly every update, so switching it off once was undone at once. While the observation car leads and carries the light, the game's own headlight calls (`HeadlightOn`, `HeadlightDim`) are now skipped, so the tender lamp stays off. When the observation car stops leading, the game takes the headlight back.

## 1.2.0

- **The observation car's headlight takes over from the locomotive's when it leads the train** (backing or pushing). The locomotive's own headlight, the tender lamp facing the train, is switched off through the game's headlight logic while the observation car is lit (bright moving, dim stopped). The game log lists the headlight states it found ("Headlight states: ...") the first time.

## 1.1.9

- **Fix: no marker lamp was ever lit.** The game log from 1.1.8 showed one marker lamp counted per car (a coach has two) and "no marker lamp on the rear car" even on the observation car. The definition's end for each marker lamp was read as a "front" or "rear" letter in a way that gave "front" for every lamp, so the rear lamp was never found. The lamp ends are now read as either car ends (F, R, 0, 1) or logical ends (A, B), converted for the way the car sits, and a lamp is red when its end is the free end of the last car. The first time each car type is seen the game log lists the marker lamp's definition fields ("Marker lamp in rr/...: ...") so a wrong reading can be spotted.

## 1.1.8

- **The game log now says what the marker lamps were set to**, each time they are redone: the train, how many cars have marker lamps, which end of which car was set red (and the position used), and how many other lamps were switched off, or that the rear car has no marker lamp. This is to tell from a log whether the lamps are being written, since a dump cannot tell the mod's changes from the player's.

## 1.1.7

- **Marker lamps are rechecked whenever cars are coupled or uncoupled**, and not only when the engineer is on: the rear of the train is found again every 2 seconds with the engineer off (using the direction it last had) and every half second with it on, and the lamps are redone when the list of cars, the rear car or the direction changes and the train is standing. (The check compared only the car count and the rear car before.)
- **`MarkerRedPosition` defaults to 3** (the value tested; it was 2). Your own `Settings.xml` value is kept.

## 1.1.6

- **All doors open at a station stop; only the vestibule door or gate immediately behind the locomotive is kept shut.** The locks from 1.1.5 (side-door cars, "vestibule" and "inner" names) and the free-end rule are gone. Every door and gate of the passenger, baggage, caboose and work cars now opens, bathroom and toilet doors included (windows are still left alone), except the gate or "Front Door"/"Rear Door" on a car end coupled to a locomotive or tender, which stays shut and is closed if open.
- **Marker lamps are automatic** (`AutoMarkers`, now on and a toggle in the settings window; the saved value is reset once with the settings version, 5). The marker lamp at the rear end of the train shows red (`MarkerRedPosition`, 2 by default) and every other marker lamp on the train, including the locomotive's and tender's, is switched off. It is set when the train is standing and the train or its direction changes. Class lights are left to the player.

## 1.1.5

- **Baggage cars, cabooses and work cars join the station stop.** Their doors open at a station stop and close as each car finishes, like the passenger cars', and are closed before the train moves. (They were only closed before moving, and baggage cars only for end doors.)
- **Inner vestibule doors and platform gates are locked shut.** On a car that has side doors (for example the 1915 Osgood-Bradley), the front and rear doors into the cabin and the front and rear gates are never opened by the mod, and are closed if they are open; only the side doors work. Controls whose name says "vestibule" or "inner" are locked too.
- **The baggage car's vestibule doors are now found.** Their definition names are "Door 5" and "Door 6" and only the clicked object is called "Rear Door" and "Front Door", so the end rule (shut beside a locomotive or tender, or at the end of the train) did not see them before. The object name is now read as well.

## 1.1.4

- **Fix: the observation car's side and vestibule doors were never worked.** Doors and gates were found by the title in the car definition, and the observation car's (`door.b`, `door.e`, `main.door`, `gate`) have no title. The name and the key are now read as well; bathroom, toilet and window controls are still left alone.
- **Fix: baggage car doors were not closed before the train moved.** Only a baggage car's end doors beside a locomotive were closed. Now every door of the baggage cars is closed, like the passenger cars', as soon as the engineer is to move. (Baggage cars' doors are not opened at stations.)

## 1.1.3

- **Fix: the gate on the wrong end was kept shut when a car sits the other way round.** Which end of a car a gate or vestibule door is on was taken from its "front" or "rear" name. It now comes from where the door or gate actually is in the world, found through the game's click toggle for it, compared with the car's coupled neighbours: a door on the side facing a locomotive or tender, or the side with no car, stays shut. The name is only the fallback if the toggle cannot be found.

## 1.1.2

- **Doors and gates are closed before the train moves, in any AE mode and at any place.** When the engineer is on with a speed above 0 and no station stop is being served, every open door and gate of the passenger cars is closed at once (also ones you opened by hand), and anything still open when the train moves faster than about 0.7 mph is closed. At a station stop the cars still close one by one as they finish; the cars still open at departure now close 0.15 s apart (was 0.5 s).
- **End gates and vestibule doors stay shut beside a locomotive or tender, or at the end of the train.** On a passenger or baggage car, a gate (for example the 1915 Osgood-Bradley's front and rear gates) or the "Front Door" or "Rear Door" vestibule door (for example on the baggage car) on a car end that is coupled to a locomotive or tender, or has no car on it, is never opened by the station stop, and is closed if it is open.

## 1.1.1

- **Fix: the doors never opened at a station stop** (1.0.9 and 1.1.0). The check used the game's `IsStoppedAtStation`, which needs the train within 0.1 m of the stop point, and the engineer halts about a metre short. It now treats the train as stopped at a station when the passenger stopper has a station stop registered within 10 m (its own arrival radius) and the train is standing. The game log says when it stops at a station and how many cars it will work, and a failure in the doors and lamps code is now logged once instead of being swallowed.

## 1.1.0

- **Doors and gates open and close gradually at a station stop.** They open car by car (about 0.8 s apart along the train) when the engineer stops at the station, and each car closes its own doors at its own time late in the stop (between 55% and 95% of the game's minimum passenger stop time), as if its loading were done. When the engineer decides to depart, any car still open closes in turn, half a second apart. The game does not track loading per car, so the closing times are spread over the stop rather than read from it.

## 1.0.9

- **Doors and gates open at station stops** (`DoorsAtStations`, on, a toggle in the settings window). While the engineer is stopped at a station stop (the game's own passenger-stop check), the doors and gates of the passenger cars open; they close when the train moves off. The key names come from each car's definition (title "Door", "Gate" or "Gates"; bathroom and toilet doors and windows are left alone), so every car model works.
- **Observation car headlight** (`ObservationHeadlight`, on, a toggle in the settings window). When a car with its own headlight leads the train (the observation car when the engineer backs the train), the headlight is bright (2) while moving and dim (1) while stopped, like the locomotive's, and goes off (0) when the car stops leading.
- **Marker lamps** (`AutoMarkers`, `Settings.xml` only, off: marker lamps are the player's). When on, the marker lamp at the rear end of the train shows red (`MarkerRedPosition`, 2 by default; each position is a quarter turn of the lens) and every other marker lamp on the train is switched off. Set when the train is standing and the train or its direction changes.

## 1.0.8

- **Train preparation works in every mode** (Road, Yard and Waypoint), not only for waypoint orders. It runs once when the engineer is switched on, set from 0 mph to a speed, or given a new mode or waypoint, and the train is standing.
- `LogCarKeys` now also writes a new dump on each of those new orders (at most one every 20 seconds), so it can be repeated without restarting the game, for example after opening a door or switching a lamp.

## 1.0.7

- **Train preparation on a waypoint order** (requested on Nexus; `PrepTrain`, on by default, a toggle in the settings window). When a standing train gets a new waypoint order, the mod releases the handbrake on every coupled car, connects the air between each pair of coupled cars with both anglecocks open, and closes the anglecocks at the two ends of the train. It waits until the train is under about 2 mph, then does it once per order, and logs what it changed to the game log. Cars are changed through the same car controls and end gear the game's own handbrake and anglecock controls use.
- `LogCarKeys` (`Settings.xml` only, off): writes `logs\carkeys_*.txt` with every key-value entry on each car of the train. This is to find the key names for passenger doors and gates and for lamps, which the next release will set at station stops. Run it with a passenger train, then a caboose and an observation car.

## 1.0.6

- **No throttle smoothing at crawling speeds** (reported on Nexus: the engineer slows down too much to couple, mostly on curved or slow industry track with an SW1 or other diesel). The smoothing and glide lag the lever by a second or two and limit its rise to 0.2 a second, which is enough for a diesel creeping at 3 mph to lose its speed before the notch comes up. Now the controller's own throttle goes through unfiltered while the target speed is under 6 mph, or a coupling approach is within 60 m (`CrawlSmoothingMaxMph` in `Settings.xml`; 0 = smooth always, as before). Not yet confirmed against a log.

## 1.0.5

- **Water stop looks again every second when it finds no column** (it waited 5 s between looks), so a column that comes into range is picked up at once.
- **A train standing still now accepts a column of any distance ahead of the tender hatch** (the minimum was 30 m, so a column just ahead of a standing train was never found). The stop then goes on at the next tick instead of waiting, and does not cancel for a close column. A moving train keeps the 30 m minimum (5 m once the stop is armed).

## 1.0.4

- **Fix: a locomotive running light could roll on without braking after a stop with no target** (reported on Nexus: it skips waypoints and coasts away until "Stop with the train brake" is switched off). That stop bails off the locomotive's own brake and uses the train brake alone, which has nothing to hold on a lone locomotive, so it rolled on unbraked until it was under 2 mph (the stop applies when the speed order is 0, the direction is changed on a moving train, or the game clears the targets, for example at a pitfall stop). Now it is only used when the cars behind the locomotives and tenders are at least half the train's weight (`DirectionStopMinTrailingPercent`, 50 by default, in `Settings.xml`; 0 = always); otherwise the game's own controller stops the train with the locomotive brake, as without the option.
- **Safety net:** if the train has not slowed by 0.5 mph in 15 s under that stop (a long descent, weak brakes), the mod hands the stop back to the controller for the rest of that stop, and the 13 psi limit lifts with it. Both are logged once in the game log.

## 1.0.2

- Added the Nexus Mods upload workflow (`.github/workflows/nexus-upload.yaml`). No code change.

## 1.0.1

- README brought in line with the settings window: the opening line, install step 3, the coast band, water stop, starting resistance, stall guard and planner-weight sections, and a rewritten settings summary that says which options are only in `Settings.xml`. No code change.

## 1.0.0

- **First release under the new name, College Educated Auto Engineer** (formerly Auto Engineer Brake Fix, which reached 2.9.16). Version numbers restart at 1.0.0. The mod identifier, folder, assembly and `Settings.xml` are unchanged, so an installed copy and its settings carry over; only the name shown in the game's mod list, the settings window and the Mod Settings Hub changes. The project moved to https://github.com/Exp232/CollegeEducatedAutoEngineer.
- Everything from the 2.x line is included: smooth throttle, brake-tap and coast-band filters, no power into speed reductions, gentle signal braking, stall guard with rollback detection, train-brake-only direction stops, water stop, shorter steam cutoff, optional realistic fuel use and starting resistance, and a simpler settings window with a separate diagnostics section (all logging off by default).

## 2.9.16

- **Water stop level defaults to 25%** (the code default was 60% while the README said 30%). A value already saved in Settings.xml is kept.

## 2.9.15

- **Starting resistance is 7 lb per ton** (was 5; real plain-bearing cars need roughly 5-10 or more to break away). The "Drag at 0 mph" slider is gone; its place is taken by a "Fades out by" slider for the speed where the drag falls to 37% (2.5 mph by default). The drag is still `StartingResistanceLbPerTon` in Settings.xml; a saved value is reset to 7 once (settings version 4).

## 2.9.14

- **Simpler settings window**: sixteen sliders became six (brake tap limit, coast band, slowing lead, locomotive brake use, starting-resistance drag, water stop level); the rest (smoothing time, pickup horizon, cutoff tolerance, stall time, resistance fade and standing time, water approach speed, the four other planner weights) stay in Settings.xml and keep working. Sections regrouped, notes shortened.
- **Diagnostics and testing section** with all the logging switches (diagnostic log, decisions, signals, CTC dump, fuel summary, tender coal and water). Decisions, signals, CTC dump and fuel summary now default to off, as the diagnostic log already did. An existing Settings.xml keeps the values it has. A change applies the next time the engineer is switched on.
- "Reset these to defaults" only resets what the window shows (not the diagnostics).

## 2.9.13

- Removed the experimental "Slowest limit in 1.5 km" setting and its code (it slowed the train far too early and was off by default). The route columns in the diagnostic log stay. An old `FullRouteTrackSpeed` entry in Settings.xml is ignored.

## 2.9.12

- Release pass: README brought up to date (stall guard and rollback behaviour, diagnostic route columns, compatibility and known limits); "Reset these to defaults" now also resets the fuel summary, fuel fast-forward and fusee toggles. No behaviour change.

## 2.9.11

- **"Slowest limit in 1.5 km" (2.9.9) is off by default and reset once** (settings version 3). The 17:14 run showed it applies the slowest limit in the next 1.5 km from the first speed drop, so the train crawled at 11-17 mph for about 140 s while the real 15 mph zone was still about 900 m away. The game's own route profile (the `zones` column) already listed every reduction 900-1450 m ahead, so it does not need this. The CSV route columns stay.

## 2.9.10

- **Route columns in the CSV** (to find why limits are met late): `routeMph`, `routeDropM` and `routeCause` give the slowest limit in 1.5 km of route as the mod walks it, where it first drops, and why (class, equipment, curve, legacy, railroad); `zones` lists the first speed zones of the route profile the game gives the rollout controller (`mph@startM`). Compare them with `targets`.

## 2.9.9

- **See the slowest track limit ahead**: in the 2.9.8 run, limits of 25 and 15 mph were listed only 0-30 m before the train reached them. The mod now walks 1.5 km of route itself and makes the Track Speed target the slowest limit on it (at the first drop), so there is no stepping down. It only lowers the game's target, and writes a line to the game log when it differs from the game's. Setting `FullRouteTrackSpeed`, on by default, toggle in the window.

## 2.9.8

- **Locomotive brake use slider**: the planner-weight slider for the locomotive (independent) brake now goes up to 5 (was 3) and has a note. Higher makes the planner trim speed and slow with the train brake instead. The wording in the settings window and README uses the game's name, locomotive brake.
## 2.9.7

- **Road mode too**: a rollback (and any other stall) in Road mode now has the same effect as in Waypoint mode. The guard latches, sets the speed order to 0 mph, holds the brakes and tells the player; setting a speed again clears it.
## 2.9.6

- **Rollback latches the stall guard at once** (Waypoint mode). The 4 s full-throttle count from 2.9.5 is gone: as soon as the train rolls back against its order (over 0.5 mph) the guard latches, sets the speed order to 0 mph, holds the brakes and tells the player. It is armed once the train has moved the ordered way or power has been applied to a standing train; a new direction or waypoint disarms it, so the run-out after a reversal does not count.
## 2.9.5

- **Stall guard in Waypoint mode**: a train at full throttle that slows to a crawl and then rolls back against its order (4 s or more of full throttle under 6 mph first) is now caught at once, wherever the planner's targets stand. In Waypoint mode the guard sets the speed order to 0 mph, holds the train with the brakes and says so; set a speed again (or a new waypoint) to retry. Before, the guard only counted full-throttle time, which the game's own change-direction stop cut short, so the train looped through throttle and rollback.
- **The guard no longer clears itself** when the planner swaps in empty targets while it stops the train: it now reads the engineer's orders (mode, direction, speed, waypoint) instead of its targets.
- **Stops use the train brake**: stopping a moving train with no speed order and nothing ahead (changing direction, or a speed order of 0) now bails off the independent brake above 2 mph and drives the train brake (still capped by `DirectionStopBrakeLimit`). The independent brake only holds the train once it is under 2 mph. The stall guard's hold does the same. New setting `DirectionStopTrainBrakeOnly` (on), also in the settings window.

## 2.9.4

- **Fix: the mod failed to load in 2.9.0-2.9.3** ("The given key 'AutoEngineer.SpeedControlLoop._ae' was not present"). The stall guard and no-power-into-reductions self-check entries named a target the check does not list. They now use the listed one, and an unknown target counts as missing instead of stopping the load.

## 2.9.3

- No code change. `CLAUDE.md` rewritten for the 0.6 rollout controller and the BuildWatcher build workflow.

## 2.9.2

- **New defaults** (your settings): realistic fuel, starting resistance, water stop (stop below 60% water, approach at 25 mph), legacy speed limit fix and detailed status are on; coast band is 1 mph. Diagnostic logging stays off by default. An existing `Settings.xml` keeps its own values; "Reset these to defaults" in the settings window now resets all of them.
- **Settings window reorganised**: sections are now Throttle, Braking and speed limits, Steam cutoff, Stall guard, Starting resistance (new: toggle, drag at 0 mph, fade-out speed, standing time), Fuel use, Water stop, Legacy speed limits, Engineer status, Planner weights, Logging and Fixes. Starting resistance can now be switched on from the window without a restart.

## 2.9.1

- **Old speed-loop code removed.** The brake-drag fix, the throttle and brake holds, the early brake release, residual braking, the PID registration and the PID columns in the diagnostic CSV (`thr_*`, `ind_*`, `tb_*`, `resMph`, `resNeedMph`, `fixBlocked`, `fixReleased`) are gone, along with their settings (`FixEnabled`, `FixLocomotiveBrake`, `SlamThrottleOnOverspeed`, `HoldThrottleWhileSlowing`, `HoldBrakeWhileSlowing`, `BrakeStartOverMph`, `BrakeReleaseLeadSeconds`, `BrakeResidual*`); an existing `Settings.xml` with them loads fine and they are dropped on the next save. `BrakeFix.cs` now only holds the control-state helpers, `DecelHold.cs` the shared target-list reads and the stay-stopped patch.

## 2.9.0

- **Stall guard is back** on the 0.6 rollout controller. It was built on the old PID loop and reported unavailable since 0.6.0. It now runs on every `ApplyRolloutCommand` (first, before the other filters): full throttle for `StallSeconds` on a grade at under 4 mph without gaining speed latches it, and a latched command becomes throttle 0, locomotive brake full, train brake 60% then full. The can't-start check, the start-up hold and the clear-on-direction/mode-change are unchanged. Settings window: "Stall guard" toggle and "Stall time" slider.
- **No power into reductions** (`AvoidPowerIntoReductions`, `ReductionHold.cs`) salvaged from "Holds while slowing" as a rollout filter: with a lower limit (5 mph or more) in sight and the train at or above it, the throttle is closed; power returns more than 1 mph under it. Skipped below 5 mph and on a climb steeper than 1.5%. Settings window toggle added.
- The rest of "Holds while slowing", the brake-drag fix and residual braking only worked on the PID loop; their self-check entries are removed.
- `Settings.xml` gets a `SettingsVersion`. Older files had `StallGuard`, `SmoothThrottle` and `AvoidPowerIntoReductions` saved as false by the self-check; they are reset to their defaults once on load.

## 2.8.4

- Throttle smoothing (2.8.3): fixed the throttle being cut to zero on a steep grade. When the train was a mph or so over a falling target the smoother's overspeed "slam" closed the lever from full to zero on a command that only lowered it one notch (EMR 1900 on a 4.6% grade: 15.5 mph to 10.3 mph over ten seconds, three times in one run, `cmdThr` 0.875 against `outThr` 0.0). That slam was written for the old PID loop, which could only lower the throttle 0.25 a tick. The rollout controller already lowers it one notch a tick and brakes when it must, so smoothing no longer slams on this path: an overspeed passes the controller's own command through. A command that brakes with the throttle already closed still closes it at once.

## 2.8.3

- **Throttle smoothing is back** on the 0.6 rollout controller. It was built on the old PID speed loop, which 0.6.0 replaced, so since 2.0.0 the self-check reported it as unavailable. The same filter as before (`ThrottleSmoothingSeconds`, default 1.6 s: low-pass, 0.2/s rise limit, 0.4/s fall limit, hand-over from the lever's real position) now runs on the notch the controller sets each tick (`RolloutThrottle.cs`, in the `ApplyRolloutCommand` prefix after the brake-tap and coast-band filters), and the glider eases the lever between ticks about 20 times a second (`GlideThrottle`). A command that brakes, any overspeed beyond `OverspeedMarginMph`, and a latched stall guard close or release the throttle at once. In the settings window (Ctrl+F8, "Fuel saving"): "Throttle smoothing" toggle, "Smoothing time" slider, "Glide between updates" toggle. `SmoothThrottle` is true in the code defaults, so a `Settings.xml` that has it false (as saved while it did nothing) must be switched on there. The `cmdMod` column shows `smooth` (also `tap+smooth`, `band+smooth`) when the lever differs from the controller's command. Untested in game: the controller reads the lever back each tick, so watch for it asking for more power than it gets (`cmdThr` against `outThr` in `ae_*.csv`).

## 2.8.2

- Water stop: a train stopped well short of the column (more than 10 m from the spout, waypoint still set) is no longer measured and "corrected" as if it had arrived. A maintenance-of-way train that stops for a task just before the water tower used to end in "I can't line the tender up with the spout" (issue #1); it now waits until it moves on and arrives. A train that never gets there still gives up after the approach timeout ("couldn't get to the column"). Untested in game; the cause is read from the code, not from a log.

## 2.8.1

- Mod Settings Hub: Ctrl+F8 opens this mod's own settings window again, as before 2.8.0, whether or not the hub is installed (2.8.0 sent it to the hub). The page still appears in the hub's window. No change to driving or fuel use.

## 2.8.0

- Works with the new **Mod Settings Hub** (`exp232/modsettingshub`): when it is installed, the settings page appears in its window (Ctrl+F7 or the button in the top-right menu). The link is by reflection (`HubLink.cs`), works in either load order, and is not listed in `Info.json`. No change to driving or fuel use.

## 2.7.5

- Logging only, no change to driving or fuel use: **diesel locomotives are now in the fuel logs**. The sampler log (`ae_*.csv`) fills `fuelId` ("diesel") and `fuelQty` (gallons in the locomotive's own tank, read from its fuel load slot) for a diesel, and has a new `dieselGps` column (the prime mover's fuel use, gallons a second, the same figure the game takes out of the tank). The fuel summary (`fuel_summary_*.csv`) has four new columns before `setup`: `dieselGal`, `dieselGalPerMile`, `dieselGalPer1000Gtm` and `dieselStandingGal` (fuel burned below 0.3 mph). Steam columns are unchanged and stay 0 for a diesel. A new column shifts the later columns; read them by name.

## 2.7.4

- Water stop: a station stop on the way to the column now comes first. At Almond the platform is 167 m short of the column, and the column's block is long, so the water stop switched to Waypoint mode 1.1 km out and the station stop ran under it. Now, while a "Station Stop" target is listed between the train and the column, the water stop stays armed in Road orders (the game serves the station as usual) and takes over once the platform is behind it. The log says "a station stop comes before the column ... waiting". The detailed status shows Station Stop, not Water Spotting, while the station is what the train is stopping for.

## 2.7.3

- Detailed status wording is closer to the game's own: **Curve Speed**, **Equipment Speed** (a curve held down by the train's tightest-rated car), **Track Class**, **Track Speed** (railroad-wide or legacy limit), **Engine Speed**, **Approach Hold**, **Stall Guard**, and for the water stop **Water Approach**, **Water Spotting**, **Water Fill** and **Water Hold**. No "(mod)" tags, curve degrees, class numbers, column names or water percentages in the status bar; they are in the tooltip (the tender's water level now reads there). The bar shows a distance only for a speed reduction ahead (a lower target than the limit in force, and the water approach); never for the limit under the train, a stall, a fill or the engine speed.
- Water stop: the approach hold (the speed step-down to the approach speed and what the train can stop from) now starts half a mile out, down from a mile (1,600 to 805 m). Heavy trains at track speed will be slowed later; the stoppable-speed ladder still applies inside it.

## 2.7.2

- Log only, no behaviour change: the `ae_*.csv` rows gain ten columns for the rollout controller's latest command: `cmdKind`, `cmdThr`, `cmdInd`, `cmdTb`, `cmdBail` as the game issued it, `outThr`, `outInd`, `outTb` as it left this mod's filters, `cmdMod` (`tap`, `band` or empty: which filter changed it) and `cmdAgeS` (seconds since it was applied). This shows who released the locomotive brake in the last metres of a station stop on an upgrade. The command is only recorded while the brake-tap or coast-band patch is installed (either setting on).

## 2.7.1

- Coast band: on a downhill the throttle used to stay closed however far below its target the train was, so it crept up to track speed at 0.1-0.2 mph a second. The grade now only keeps the power off when it will bring the train to its target within `CoastBandAssistSeconds` (new, 30 by default, slider "Pickup horizon"; 0 = the old rule). Slower than that the engineer opens the throttle and accelerates. Only affects runs with the coast band on.

## 2.7.0

- **Swinging spouts are now their own mod, College-Educated Spouts** (`exp232/collegeeducatedspouts`, 1.0.0), which is compatible with this one and highly recommended, but not required. All spout code, settings (`SpoutSwing`, `SpoutSwingDegrees`, `DropSpoutSwingDegrees`, `HatchWidthFactor`, `SpoutSwingDegreesPerSecond`), the "Swinging spouts" section of the settings window and its self-check entry are removed from this mod. Existing `Settings.xml` files still load: the old entries are ignored. Move `spoutswing.txt` to the new mod's folder if you edited it.
- The water stop still counts a hatch the column's spout can turn to as in reach, now by asking College-Educated Spouts when it is installed (`SpoutBridge.cs`, found by reflection; no reference to it). Without it, the water stop is as before.
- `Info.json` lists College-Educated Spouts as an optional dependency (`>=1.0.0`). The new mod refuses to load next to Auto Engineer Brake Fix older than 2.7.0, so there is never a double set of patches.

## 2.6.12

- Water column: takes back 2.6.11's mesh split. Asking the game's graphics side for the pole mesh's buffers emptied the mesh, so the pole was missing in game (`index buffer is null` in `Player.log`). The mesh is no longer touched. Instead the two still meshes are treated differently by height: the 5.4 m pole with its head bracket turns with the arm, and the 3.4 m lower mesh (the base) stays square.

## 2.6.10

- Water column: 2.6.9 could not split the pole mesh (the game's mesh is not readable, so `Player.log` showed nothing and the head stayed square to the track). A still mesh taller than 2.5 m (the pole with its head bracket) is no longer held square: it turns with the arm, so the head points with the spout. Only the low pieces (the square base) stay still. The split code is removed from use.

## 2.6.8

- Water column diagnostics only (no change in behaviour): after the arm swings out, and again once it is stowed, `Player.log` lists how far every mesh of the column has turned since it was parked (position about the axis / facing). The pipe swings 90° with the clip, so any piece of the stand that shows far less than that is the one left square to the track.

## 2.6.7

- Water column: takes back 2.6.6's swinging of the head, lever and hanging weights. It put the weights and crane out of place when stowed and spun them when the column turned. Those pieces are back to following the game's clip. Instead the log now records, while the clip plays, where the pipe and each of those pieces point (`clip down` / `clip up` lines in `Player.log`), so the next change can be built on what the clip really does.

## 2.6.5

- Swinging spouts: the stand now turns to the hatch first and only then lowers. The fill point is held out of reach until the turn has finished (within 1.5°), so loading, and with it the lowering animation, starts after the arm points at the hatch instead of while it is still swinging round.

## 2.6.4

- Water column swing: the click handle is now looked for again for ten seconds after the column loads, in case the game parks it on the arm late, and it is logged (where it sits, whether the mod turns it) once the arm has swung, to find out why it can miss.

## 2.6.3
- Swinging spouts, after the 2.6.2 test: the column's base now stays square and the tower is right, but the column's **click handle** did not engage once the arm had turned, and did not turn with it on the stow. The handle is a separate collider ("Control") that the prefab moves out of the animated arm when the column is built (`PrefabRuntimeReparent`), so it stays at the arm's parked spot while the arm turns away. Any such handle that is not on the animated arm is now turned with the arm each frame, about the same axis, and put back when the mod unloads. `Player.log` lists it under "also turning".

## 2.6.2
- Swinging spouts, after the 2.6.1 test: the tower's spout and hose chains turned as intended, and the column swung its arm over the tender, but the **column's base turned with the arm** (its square concrete pad ended up crooked beside the track). The base is part of the same animated object that turns. Renderers at the column's foot (within 0.5 m of its axis and no more than 0.25 m above it) are now turned back by the same angle about the same axis each frame, so the pad and flange stay square to the track and only the arm and pole turn. `Player.log` lists the parts held still. The click handle on the arm (outside the turning object) stays where it was; a column whose foot is built differently may need its parts adjusted.

## 2.6.1
- Swinging spouts, after the 2.6.0 test (Bryson, `Player.log`): the fills worked as before (EMR 1 44 s, EMR 5000 104 s) and nothing errored, but two things were wrong in the code.
  - **Both kinds were taken for drop-only spouts (15 degrees).** The test used `engageAfterNormalizedTime`, which is 0.00 on both the water column ("Water Column Arm") and the tower ("Scene"). The kind is now read from where the spout is parked: more than 1.5 m (flat) from the loader's fill point means it swings in from beside the track (the water column: 4.2 m, so up to `SpoutSwingDegrees`, 180); near it means it hangs and only drops (the tower: 0.7 m, `DropSpoutSwingDegrees`, 15). The dump in `Player.log` gives the distance.
  - **The tower turned its whole model.** The tower's animated object also holds the tank, legs and collider, so a larger swivel would have turned all of them about the tank's foot (7.3 m from the track). Drop-only spouts now turn only their own parts (the children named "spout" or "hose"), each frame after the animation, about the spout's hinge (about 3.1 m from the fill point), and put them back when the mod unloads. Side-to-side columns are unchanged: the whole column turns about its own axis (3.0 m arm).
  - The test only had trains stopped within 0.05 m of the spout (turns of 0.2 and 0.9 degrees), so a real turn toward an off-centre tender has not been seen yet.

## 2.6.0
- New, off by default: **swinging water spouts** (`SpoutSwing.cs`; "Swinging spouts" in the settings window, effective at once).
  - When a water column or tower spout is asked to load (by the player or the water stop), the host finds the nearest reachable tender hatch and the spout turns toward it about its own pivot before and while it drops. The game's clip (swing and drop, `ClearanceLimitedController`) plays unchanged on top, so the drop still stops 0.4 m above the tender. The angle is written to the column's synced key `aebf.swingYaw`; the spout turns back when it is put away.
  - Two spout kinds, told apart by the clip: side-to-side columns (clearance easing starts after a first phase, `engageAfterNormalizedTime` > 0) turn up to `SpoutSwingDegrees` (180) each way; drop-only spouts get a prototypical swivel of up to `DropSpoutSwingDegrees` (15) each way.
  - Hatch shape: the fill check (`CarLoadTargetLoader.LoadSlotFromCar`, prefix) uses an ellipse in the car's frame instead of the game's circle: half-length = the game's hatch radius, half-width = radius x `HatchWidthFactor` (2), each plus the loader's 0.2 m. The fill loop's position read (`LoadLoop`, transpiler) uses the turned spout tip.
  - `spoutswing.txt` in the mod folder: `hatch <car definition identifier> <half-length> <half-width>` for tenders that do not follow the rule, and `spout <map object id or structure name> <degrees>` for a column's own limit. Written with examples on first run; re-read at map load.
  - Diagnostics in `Player.log`: once per structure kind, the spout's object tree, clip, pivot, arm length, whether the loader rides on the spout, and the kind and limit chosen; the first time each spout is down, where it really fills; each turn (car, tender identifier, angle, fit, hatch size used).
  - Water stop: a hatch outside the fixed spot but within the turning spout's reach (fit 0.9 or better, 1 = hatch edge) counts as spotted, and the log says so.
  - Untested in game: the pivot is taken as the animated spout object's own origin; check the dump and the first swing at each kind of column.

## 2.5.14
- Water stop, fast forward test: EMR 5000 (1,907 t) took water at Almond (al-water) during fast forward (time scale 14 to 34) on the first spot, from Waypoint orders (2.5.8). The hatch ended 0.52 m past the spout, inside the 0.55 m reach but close to its edge. The train stopped 1.00 m before its waypoint there, against 1.24-1.78 m for the same train at Bryson, so the gap varies by about 0.4 m at one weight. Suspects: track grade, and the fast-forward time scale.
  - The "the train stopped ... before its waypoint" log line now also gives the track grade under the lead end in the direction of travel (rise over the next 30 m) and the time scale, so the variation can be matched against them. Logging only; nothing else changes.
  - Seed point for 1,907 t: 1.4 m (six measured stops, 1.00 to 1.78 m).

## 2.5.13
- Water stop weight table: new starting point for 146 t (EMR 1 with cars: 0.74 m, and the table's prediction of 0.74 m put the hatch 0.00 m from the spout), and the 1,907 t point is now the mean of five measured stops (1.5 m). Stops the mod measures still add to the table in `stopgaps.txt`.

## 2.5.12
- Water stop: one **weight table** for every train instead of gaps remembered per locomotive. How far a train stops before its waypoint depends on its weight, not on its engine: EMR 1 (74 t) stops 0.6-0.75 m short of its waypoint, EMR 5000 (1,907 t) 1.2-1.8 m. The table starts from those two measurements, reads smoothly between and beyond them (a Gaussian kernel across ln(weight), width 1.0), and every stop the mod measures (the approach, and each correction) adds a point at that train's weight, so weights that get hauled often follow their own results. The newest 20 of each kind are kept in `stopgaps.txt` in the mod folder (`a|c <gross tons> <gap>`); `Player.log` shows the weight and the gaps used. The per-locomotive file from 2.5.10 and 2.5.11 is ignored.

## 2.5.11
- Water stop: the learnt stop gaps are now kept per locomotive **and train weight** (`stopgaps.txt` has the car id, gross tons, approach gap and correction gap; up to 8 weights per locomotive). How far a train stops before its waypoint depends on its mass, and the same engine hauls different trains. A stop uses the entry nearest in weight (within 25%) and otherwise the defaults; each stop updates the entry for its weight, or adds one. `Player.log` says which it used. An old `stopgaps.txt` from 2.5.10 is ignored (the format changed) and replaced when a stop learns something.

## 2.5.10
- Water stop, 2.5.9 test: both trains filled. EMR 5000 stopped 0.21 m past (stop gap 1.24 m); EMR 1 stopped 0.78 m past on the approach (gap 0.67 m), then needed two corrections (0.60 m short, then 0.14 m short) because its first correction still used the default gap.
  - The learnt stop gaps are now kept per locomotive in `stopgaps.txt` in the mod folder and loaded next time, so the first approach of a later game already aims with them (they were forgotten at every restart).
  - The default gap for a correction's waypoint is 0.7 m (was 1.2 m): corrections measured 0.57-0.75 m on EMR 1.

## 2.5.9
- Water stop, small consists: the 2.5.8 test shows the train stops a different distance before its waypoint depending on the consist (EMR 5000 shoving 274 m: 1.4-1.8 m; EMR 1 alone: about 0.6-0.7 m). EMR 5000 filled on the first spot (0.33 m short, inside the 0.55 m reach). EMR 1 stopped 0.78 m past the spout, and its three corrections, each placed a fixed 1.2 m beyond the move, swung 0.78 past, 0.64 short, 0.62 past, 0.64 short, because the train really stops about 0.57 m before a correction's waypoint.
  - The mod now learns how far before its waypoint the train stops, per locomotive: from the approach (the aim past the spout against where the hatch ended up) and from each correction (the waypoint distance against the distance actually moved). The next approach aims with the learnt figure, and corrections use theirs (never under 1.15 m out, since a waypoint within about a metre counts as reached at once). The log shows both figures.

## 2.5.8
- Water stop now also works for an engineer on **Waypoint orders**. Fast forward (`FastForwardWrangler`) only runs while an engineer has a Waypoint order, so the stop, which started only from Road orders, never fired when the engineer was switched to Waypoint mode to fast forward. It now takes water for a column that lies before the waypoint (the engineer's own remaining waypoint distance decides; a column beyond the destination is skipped), and puts the original waypoint, direction and speed back afterwards. Hold (spotting failed) still stops in Road mode at speed 0. A stop in progress is cancelled if you change the mode, waypoint, direction or speed. Note: fast forward ends by itself when the engineer is about to arrive at a waypoint, which includes the spot waypoint at the column.

## 2.5.7
- Legacy speed limits: the speed boards are gone. Putting a board at each end of every limited stretch gave far too many on sidings. The mainline fix (clearing the legacy limit inside CTC blocks) is unchanged, and branches, yards and spurs keep their limits without boards. Boards left in a save by 2.5.5 are taken down once per load.
- Water stop: the log now records the game's time scale when a stop is planned and when it switches to Waypoint mode, to find out what happens during fast forward. Fast forward (`FastForwardWrangler`) only runs while an engineer has a Waypoint order, ends when none has, and stops on any game notice; a Road-mode water stop was not designed around that yet.

## 2.5.6
- Water stop, after the 2.5.5 run:
  - **Reach:** at Whittier the hatch stopped 0.45 m short, which is inside the spout's reach (column 0.2 m + F-71 hatch 0.4 m), but the mod's own tolerance was 0.35 m, so it tried to correct instead of filling. It now uses the loader's own reach (`CarLoadTargetLoader.radius` + `CarLoadTarget.radius`, less 5 cm) and counts the sideways offset too.
  - **Aim:** the two Whittier shoves show the train stopping 1.42-1.45 m before its waypoint (0.5 m allowance: 0.92 m short; 1.0 m: 0.45 m short), so the waypoint now goes 1.45 m past the spout position.
  - **Corrections:** Yard mode made no move for 0.45 m, just as a short waypoint made none for 0.92 m. Corrections are waypoints again, placed the move plus 1.2 m out (the game counts a waypoint within about a metre of the train as reached), at up to 10 mph, up to three, as far as 100 m either way. Backing up uses the other end of the train as the leading end.
  - **Approach speed:** at Dillsboro the column is about 60 m inside its block; the switch to Waypoint mode came at 25 mph with the hatch 62 m out, and the train ran 67 m past. Within the slow-down mile, the Road speed now also steps down to one the train can stop from in the distance left (gentle braking of 0.12 m/s², in 5 mph steps, at least 5 mph): about 25 mph at 600 m, 15 mph at 300 m, 5 mph under 100 m.
  - **Re-arming:** after you take over a stop, the engineer plans no other water stop for 5 minutes (it picked the next column within seconds).

## 2.5.5
- New, off by default: **legacy speed limits** (`LegacySpeedLimits`; "Fix legacy limits" in the settings window, effective within a few seconds). 0.6 removes the old speed boards (`TrackConditionController` deletes every "speed:" sign) but `TrackSegment.speedLimit` from the map still caps the auto engineer's track speed: on the Bryson map 382 segments are 25 mph, 83 are 15, 47 are 30 and 66 are 45, none of them shown (reported as forum topic 306).
  - Mainline, meaning any segment inside a CTC signal block (`CTCBlock` track spans; main tracks and signalled sidings): the legacy limit is cleared, so the railroad limit, curves and track class decide.
  - Branches, yards and spurs: the limit stays, and a speed board (the game's own "tsr" board, as used for player speed signs) goes up at each end of every limited stretch, with a tooltip. The boards are stored under the key prefix `aebf-legacy-speed:` and rebuilt on every load (host only).
  - In memory only: switching it off, or unloading the mod, puts the limits back and takes the boards down. `Player.log` gives the counts.
  - Side effect to know: the game's track wear and tie-paint checks use the same limit, so cleared mainline limits count as higher allowed speeds there too.
- Detailed status: a map limit now reads "Legacy limit" (it was "Posted limit", but nothing is posted), and the tooltip says where it comes from.
- Water stop spotting, after the second Whittier miss (hatch 0.92 m short, both corrections did nothing): the game completes a waypoint as soon as it is within 1 m of the train's end (`AutoEngineerPlanner.IsUnderTrain`), so a sub-metre waypoint is "reached" at once and the train never moves.
  - The waypoint now goes 1.0 m past the spout position (was 0.5 m, Waypoint Queue's figure).
  - Corrections are made in Yard mode with a move distance (the game counts down the metres actually travelled), up to three. A correction that moves the train less than 10 cm is counted as stuck; two of those end the attempt.
  - If no water flows within 30 s, the spout goes up, the spotting is measured again and corrected, and filling is tried once more.
- Water stop failure handling: when spotting fails or the water stops coming in below 95%, the engineer no longer drives off short of water. It stops at the column (Road mode, speed 0) and says so. If you take water by hand, it resumes its road orders once the tender is full and the spout is up; any orders you give end the stop. The detailed status shows "Water stop (mod): holding at …".

## 2.5.4
- New, off by default: **detailed engineer status** (`DetailedStatus`; "Detailed status" in the settings window under "Engineer status", effective at once). It replaces the planner's status line (`AutoEngineerPlanner.SetPlannerStatus`) with the same choice of limit, then:
  - says what sets a "Track Speed": "Posted limit", "Railroad limit", "Track class N", "Curve N°", or "Curve (equipment)" when the curve is sharper than the tightest-rated car in the train (the game cuts the speed towards 5 mph there);
  - adds the distance to a limit or stop ahead ("in 420 ft", "in 1.2 mi"), refreshed whenever the planner runs (every 0.5 s above 30 mph, 1 s below, 3 s stopped);
  - shows "Engine top speed" when the locomotive's top speed (where its tractive effort runs out) is below the limit;
  - names this mod's own events: water stop approach, spotting and filling (with the water level), approach hold, stall guard.
  - The status tooltip lists the reasoning (for equipment: which car, its rating, the curve and what the track alone allows), the engine top speed and the next five targets with distances. Host only for the tooltip; the line itself is the game's synced status.
  - `StatusMetric` ("Metric distances") switches feet and miles to metres and kilometres.
- Water stop: the tender stopped with its hatch out of the spout's reach on the 2.5.3 Whittier shove (no water flowed, it gave up after 90 s). The lead-end-to-hatch distance was a straight line, which is shorter than the track with 270 m of train on a curve; it is now measured along the track (the point on the train's own track nearest the hatch, in 1 m and then 5 cm steps).
- Water stop: once stopped, it measures how far the hatch is from the spout along the track and logs it. If it is more than 0.35 m off (the reach is 0.6 m), it pulls ahead or backs up by that much at 5 mph in Waypoint mode, up to twice, before calling for water.

## 2.5.3
- Water stop fix for shoved trains (cars ahead of the engine). On the reverse test the Whittier stop cancelled with "the column is no longer ahead on the lined route": the Whittier tower sits about 35 m inside block `wh-mm` from its `wh-e` end, so coming in from that end with 274 m of cars ahead of the tender the lead car reached the tower before it was seen in the block, and the "column ahead" check, which was measured from the lead car, failed.
  - Distances (search, slow-down point, "still ahead") are now measured from the tender's water hatch: the walk starts at the lead end moved back along the track by the lead-end-to-hatch distance. The stop is only abandoned once the hatch itself is within 5 m of the column or past it (a new column is still only picked 30 m or more ahead of the hatch).
  - The switch to Waypoint mode happens when any car of the train is in the column's block, or when the lead end has already passed the column.
  - With the engine leading nothing changes in practice (the hatch is about 23 m behind the pilot on the test train). `Player.log` lines now say "hatch ... m from".

## 2.5.2
- Water stop: the tender's water hatch now opens when the engineer calls for the spout and closes again when the spout is put away (left open if it was already open), with the same message as clicking it. The hatch key differs between tenders (`water.hatch` on the F-71 and T-17, `hatch.water` on the B-65, `hatch` / `top.hatch` on the K-28 saddle tank), so the mod picks a toggle with "hatch" in its key, preferring "water", then the one nearest the water filler; `Player.log` names the key used. Cosmetic: the column's loader does not check the hatch.

## 2.5.1
- New, off by default: **coast band** (`CoastBandMph`; slider "Coast band" in the settings window, effective at once; 1 mph suggested). Road and Waypoint modes, above 5 mph. It changes the speed controller's commands, not its plan:
  - Power off: the throttle closes when coasting would not lose speed (gravity at least the train's Davis resistance, the game's own `TrainPlantModel.DavisResistanceLbs`) and the train is within the band below its target. On a grade where gravity beats resistance by 10 lb per ton or more (about 0.1 mph a second of free acceleration), the throttle stays closed however far below the target the train is.
  - Brake on: a train-brake application waits until the train is more than the band over its target, unless a lower limit or a stop ahead needs it (the same look-ahead windows as brake tap suppression).
  - Why: on the 2.4.7 stock-fuel round trip the downhill leg spent 6.8 minutes powering and 7.6 minutes braking with only 3.1 minutes coasting while gravity was helping, and over the trip the throttle went straight to a brake application 46 times, usually within a second.
- The fuel summary has two new columns before `setup`: `powerCuts` and `brakesHeld` (commands changed by the coast band); `setup` has `band=`.
- Water stop and coast band share no state; nothing else changed.

## 2.5.0
- New, off by default: **water stop for Road-mode engineers** (setting `WaterStop`; switch and sliders in the settings window under "Water stop (Road mode)", effective at once).
  - When the tender's water falls below `WaterStopPercent` (default 30%), the engineer looks ahead along the route as it is lined (up to `WaterStopSearchKm`, default 30 km) for the nearest water column or tower, says where it will take water, and slows to `WaterStopApproachMph` (default 20 mph) within about a mile of it.
  - It switches to Waypoint mode only once the lead car is in the column's CTC signal block, so the player's routing and signals are kept up to that block (Waypoint mode may throw switches inside it). Where the column is not in a CTC block it switches within `WaterStopApproachMeters` (default 600 m).
  - The waypoint puts the tender's water hatch (the tender's `LoadTarget`) under the spout. Stopped there, it asks the column's own loader to load (the `CarLoaderSequencer` "wants loading" key, as the game's own sequence uses), waits until the tender is full, puts the spout away and returns to Road mode with the direction and speed it had.
  - The player changing the orders cancels it. If it cannot reach the column within 20 game minutes, or no water flows for 90 seconds, it gives up and returns to Road mode. A column it gave up on or cancelled is skipped for 10 game minutes. Host only.
  - `Player.log` lists the water columns found (id, place, block, fill rate, reach) once per session and every step of each stop.
  - The spotting arithmetic and the loader request follow the refuel feature of PrinceOfPluto's Waypoint Queue mod (MIT licence).

## 2.4.10
- Realistic fuel use (off by default): new evaporation curve, so less coal for the same steam. Water per pound of coal is now 8 at light firing, 7 at moderate firing (about 650 lb of water per sq ft of grate per hour) and 5.5 at heavy firing (935), falling slowly to 5 beyond; it was 7.5 at light firing falling to 5 at 1,000. The new points sit between Ralph Johnson's road figures (6.5 at 100 lb of coal per sq ft per hour, 5.5 above 170) and Goss's superheated test-plant result (about 7.3 at 200 psi; *Superheated Steam in Locomotive Service*, 1910). Water use is unchanged. Replayed over the logged Bryson to Sylva round trip (EMR 5000, about 1,931 tons), coal falls about 8% (9,247 to 8,505 lb; 126 to 116 lb per 1,000 gross ton-miles; 3.7 to 3.4 lb per indicated horsepower-hour) and water per pound of coal rises from 6.3 to 6.8. No setting or default changed; `CoalScale` still multiplies the result.
- README: the realistic fuel section now compares with Goss's test-plant figures and the ICC's Class I fuel statistics (1921-1943) instead of the second-hand McAuliffe figures.

## 2.4.9
- Documentation only, no change in behaviour. The README and the `SteamLbPerIhpHour` comment no longer claim a realistic range or "about 112 lb" for realistic fuel. They now give the measured figures (about 126 lb of coal and 95 gal of water per 1,000 gross ton-miles on the Bryson to Sylva round trip, against 172 and 153 with the game's own use) and cite the only outside figures found, McAuliffe's *Railway Fuel* (1927) as quoted on a Trains.com forum: 139, 161 and 159 lb of coal per 1,000 gross ton-miles for Union Pacific 1925, Santa Fe 1923 and all US railroads 1925. The older "80-110 lb" and "realistic water stops" wording had no source and is removed.

## 2.4.8
- Fix in realistic fuel use (off by default): the cutoff term of the steam rate now uses the real cutoff. `SteamEngine.reverser` is the lever position (the game maps lever 0.1 to 1 onto a cutoff of 0.15 to 0.85 with `TrainMath.ReverserToCutoff`), but the model used the lever value as if it were the cutoff, so it overstated the cutoff term at long cutoffs (lever 0.64 is cutoff 0.57). Replayed over the logged 38.4-mile round trips this lowers the modelled burn by about 2.4% coal and 1.7% water (9,477 to 9,246 lb coal, 7,105 to 6,985 gal water; 129.2 to 126.1 lb coal per 1,000 gross ton-miles). No setting or default changed (steam rate 21.5, cutoff effect 0.5); raise the steam rate by about 2% in `Settings.xml` to keep the old totals.

## 2.4.7
- Realistic fuel use can now be switched on and off in the settings window (Ctrl+F8, section "Fuel use"), with effect at once and no restart, so a stock-fuel run and a realistic run can be made in the same session. The patch on `SteamEngine.UpdateConsumption` is now installed whenever the engine members it needs exist, even when the setting is off at start-up, and does nothing while the setting is off (the game's own rates stay). The self-check line for it reads "off (can be switched on in the settings window)" when off. The steam rate, efficiency and coal scale are still edited in `Settings.xml`. Default unchanged (off). The "Reset these to defaults" button does not touch it.

## 2.4.6
- Logging only, no change to driving or fuel use. The sampler log (`ae_*.csv`) has a new `tons` column after `cars`: the gross weight in short tons of everything coupled to the locomotive (locomotive, tender and every car, loads included), refreshed every 2 seconds. The fuel summary (`fuel_summary_*.csv`) has four new columns before `setup`: `grossTons` (current), `gtMiles` (gross ton-miles run so far, using the weight at each moment), `coalPer1000Gtm` and `waterGalPer1000Gtm` (blank until 20 gross ton-miles). This lets runs with different trains be compared, and the realistic fuel steam rate be checked against published coal per 1,000 gross ton-miles. A new column shifts the later columns in the sampler log; read them by name.

## 2.4.5
- Fix (game bug worked around): a placed fusee no longer throws an error on every frame during fast-forward. `UI.FastForwardWrangler.Start` shows a `FadeOut`, and `FadeOutController.Show` sets the main camera's `enabled = false` half a second later (`Hide` turns it back on when fast-forward stops). `Camera.main` only returns an enabled camera, so it is null for the whole fast-forward, and `Effects.FuseeRenderer.Update` does `Camera.main.transform` without a check (the method it calls next, `UpdateEmission`, does check). Logged: 1,031 `NullReferenceException`s from `FuseeRenderer.Update` in one fast-forward with a fusee near the train, none in the same session without one. The new prefix on `FuseeRenderer.Update` skips the update while there is no main camera and does nothing otherwise. Setting `GuardFuseeCamera` (default on; also a switch in the settings window, effective at once). The first time it acts, `Player.log` says so. Reported to the developers.

## 2.4.4
- Fix (game bug worked around): fuel and water are charged for the game time that has really passed when time is sped up. `BaseLocomotive.PeriodicUpdateBody` waits `WaitForSeconds(1f)` and calls `PeriodicUpdate(1f)`; a coroutine resumes at most once per frame, so when a frame covers more than a second of game time (the 0.6.1 fast-forward) one second is charged and the rest is lost. Logged: at normal speed the tender lost 6,315 lb of coal against 6,322 lb computed from the burn rate; in fast-forward it lost 36% of the computed amount (coal and water alike, 2,250 lb against 6,319 lb). The new prefixes on `SteamLocomotive.PeriodicUpdate` and `DieselLocomotive.PeriodicUpdate` replace `dt` with the game time since the previous call for that locomotive, only when it is over 1.25 s (capped at 60 s), so normal speed is unchanged. Setting `FuelFollowsTimeWarp` (default on; also a switch in the settings window, effective at once). The first time it acts, `Player.log` says so.
- The logs' fuel numbers (`fuel_summary`, `coalLbs`) come from the burn rate in game time and were never affected.

## 2.4.3
- Defaults changed after A/B runs of Bryson to Sylva Interchange and back (EMR 5000, about 38.4 miles, 79 minutes moving, six configurations): `SpeedReductionLeadSeconds` 6 to **10** and `BrakeTapSuppressMph` 0 to **2**. Together they used about 3% less coal on the round trip (9,474 lb against 9,747 to 9,768 lb) for the same time, with the saving on downhill running (about 8%) and none uphill. A lead of 14 gave no further gain; Undershoot margin 1.5 and 2 and cutoff tolerance 8 gave nothing more and are left at their old values (1 and 3). Run-to-run noise was about 0.5 to 1%, and it is one route and one locomotive.
- Existing `Settings.xml` files are read as they are, so installs that already have the file keep their own values. To take the new defaults, set the two values by hand, use the window's reset button (which resets the window's values to the new defaults) or delete the file.
- The self-check now shows "Brake tap suppression: enabled" by default; set `BrakeTapSuppressMph` to 0 to turn it off.

## 2.4.2
- Logger: every `fuel_summary_*.csv` row gets a `setup` column with the settings window's values at that moment (for example `tap=2;lead=6;cut=3;over=1;under=1;margin=2;ceil=1;indep=1`), so a run records how it was set rather than relying on Settings.xml. The settings window also writes `Settings saved: ...` to `Player.log` on each save. Reason: a run meant to test Undershoot margin 2.0 left `PlanUndershootDeadbandScale` at 1 in Settings.xml and gave the same coal as the run before it, so it could not be told whether the value had been applied.
- Behaviour is otherwise unchanged.

## 2.4.1
- Fix: brake tap suppression never fired on a Bryson to Sylva run (`tapsSuppressed` 0 with the limit at 2 mph; 331 lb/mi against 329 without it). The run was in Waypoint mode ("Running to waypoint" in every target list) and the filter only allowed Road mode. It now allows Road and Waypoint. A stop target within the larger of 1500 m and 80 s of travel, or a lower limit within 600 m / 40 s, still leaves the application to the controller, so stopping accuracy at a waypoint is not changed. Yard mode is still left alone.
- Logger: `fuel_summary_*.csv` gains a `tapWhy` column, a running count of why first brake applications were not suppressed (`locoBrake`, `handleDown`, `cylinders`, `mode`, `slow`, `overLimit`, `gaining`, `limitAhead`, `stopAhead`), to show which condition is holding the filter back.
- Settings window: planner weights show as 1.00 (the "(stock)" text did not fit in the slider handle); the explanatory text and self-check lines are smaller and dimmer.
- Behaviour with `BrakeTapSuppressMph` at 0 is unchanged.

## 2.4.0
- New: in-game settings window, built with the game's own panel builder and opened with **Ctrl+F8** (`SettingsHotkey` and `SettingsHotkeyCtrl` in Settings.xml change the key). It has sliders for the brake tap limit, the slowing lead, the cutoff tolerance and the five planner weights, a switch for the fuel summary log, a reset button, and the self-check result for each feature. Changes apply at once and are written to Settings.xml as they are made (through a temporary file). The window is registered again after each map load, because the game forgets custom windows when a map unloads. It does nothing at the main menu.
- Features that the window can switch on while the game is running (brake tap suppression, early slowing, planner weights) now install their patches whenever the game members they need exist, even when the setting is off at start-up; each patch does nothing while its setting is off or at the game's value. Before this, a feature that was off at start-up needed a restart. Self-check lines for them read "off (can be switched on in the settings window)". Features that choose their patches by other settings (cutoff, realistic fuel, logging, and so on) are unchanged and are still edited in Settings.xml.
- Build: the project also references `Unity.InputSystem.dll`, `Unity.TextMeshPro.dll` and a few of the game's other assemblies when present, because the panel builder's method signatures mention their types.
- Behaviour with the default settings is otherwise unchanged.

## 2.3.1
- Fix: the fuel summary counted a train brake handle at a small reduction as braking. The engineer often parks the handle at a 5 psi reduction that leaves the car cylinders empty (log: set 0.0556, cylinders 0.02 psi, throttle 1.0 for 98 s), so the "both" column and the brake and tap counts were too high. Braking, overlap and brake applications are now judged by the average cylinder pressure (above 1 psi, locomotive or cars), read four times a second of game time.
- Fix: brake tap suppression only fired when the handle was fully released, so a handle parked at a small reduction defeated it. It now fires on the first real application: handle at most a 10 psi reduction and car cylinders at or below 1 psi. The self-check also needs `AutoEngineer.AverageTrainBrakeCylinder()` for this feature.
- Behaviour with `BrakeTapSuppressMph` at 0 is unchanged.

## 2.3.0
- New: fuel summary log. `logs\fuel_summary_*.csv` gets one cumulative row per engineer about every minute of game time (`LogFuelSummary`, on by default): minutes, miles, coal, coal per mile, water, and coal and minutes split into powered, coasting, braking, "both" (throttle open while the train brake is applied) and standing, plus counts of brake applications, brake taps (an application that took off under 3 mph) and taps suppressed. For a trip, subtract the first row from the last. Use it to compare settings on the same route.
- New: brake tap suppression (`BrakeTapSuppressMph`, default 0 = off, so defaults are unchanged). When the train is within this many mph over its target, is not gaining speed, and no lower limit or stop is near enough to matter, the controller's first train-brake application from released is replaced by a coast. If the speed climbs past the margin or something ahead comes into range, the controller's own command goes through. Road mode only. Suggested first value: 2. Does not depend on `FixEnabled`; the self-check turns it off if `SpeedControlLoop.ApplyRolloutCommand` or its fields are not found.

## 2.2.6
- Fix: the 2.2.4/2.2.5 workaround ran (`Player.log`: "CTC fix: block sy-w removed from signal sy-w-eb") but the signal still dropped to Stop in the same second block `sy-w` went occupied (23:22:05, emergency stop 23:22:09). Taking the block off the signal's own list was not enough: an interlocking signal also shows Stop when a block on the outlet its route leads into is occupied (`Interlocking.BlockAndNexSignal`). `CtcDropBlocks` now also removes the block from the interlocking outlet(s) that the signal's routes use in its direction of travel, and the log line says how many entries came from each place.
- Logger: `ctc_dump_*.txt` gains an interlockings section (switch sets, outlets with their blocks and next signal, routes) and each signal's interlocking and route mapping, so the outlet data can be checked.
- Behaviour is otherwise unchanged.

## 2.2.5
- Fix: the 2.2.4 CTC block workaround did not run on game 0.6.1. It was gated on `FixEnabled`, and the self-check switches `FixEnabled` off on 0.6.1 (the brake-drag members `trainBrakeController`, `independentController` and `throttleController` are not found, see the self-check in `Player.log`). The workaround now depends only on `CtcDropBlocks` being set. The statement in 2.2.4 that it applies with `FixEnabled` on is wrong.
- Behaviour is otherwise unchanged.

## 2.2.4
- Temporary workaround for the Sylva West eastbound signal (`sy-w-eb`) dropping to Stop about 45 m before a train, which makes the auto-engineer's emergency stop fire from 25 mph. Cause (from `ctc_dump_*.txt` and `Player.log`): the signal's protected-block list contains only block `sy-w`, whose span lies 12.9 to 50.6 m short of the signal, and the block goes occupied as the train enters it (the same second as the signal change in two runs). Every other signal with protected blocks has them starting 5 to 7 m ahead of it. New setting `CtcDropBlocks` (default `sy-w-eb:sy-w`; comma-separated `signalId:blockId` pairs; empty = off) takes the named block off the named signal's list at runtime each time a map loads, then asks the signal to recalculate. Nothing in the map or save is changed, and the pair is ignored if it is not on the map. Remove the setting when the game fixes the block (the game's own earlier fixes for the same kind of fault, RR-178, RR-783 and RR-787, moved block boundaries in the map).
- Does not need the logger. Self-check: new feature "CTC block fix".

## 2.2.3
- Logger: new file `logs\ctc_dump_*.txt`, written once per game session when the first engineer is enabled (`LogCtc`, default on; needs `LogEnabled`). It lists every CTC block with its track spans (segment, end, distance, position, length) and every signal with its position, its aspect, the blocks it protects and the distance from the signal to each span end of those blocks. Read-only; nothing in the game is changed.
- Why: the Sylva West eastbound signal (`sy-w-eb`) drops from Approach to Stop about 43 m before a train. `Player.log` shows block `sy-w` going occupied at the same second in two runs. A signal shows Stop whenever a block it protects is occupied, and a block is occupied when any car is on one of its spans, so the span of `sy-w` appears to start short of the signal. The game's own fixes for the same kind of fault (RR-178, RR-783, RR-787 in the release notes) moved block boundaries in the map. The dump gives the numbers needed to decide whether a runtime trim of that span is possible.
- Behaviour is unchanged.

## 2.2.2
- Logger: `sigMastM` is removed from the main CSV and from `signals_*.csv`. It read a constant (709.6 in the 28 Oct run) because the locomotive's `Component` transform does not follow the train, so it never measured anything.
- Logger: two columns replace it, in both files. `sigRawM` is the signal distance as the game built it, taken in `SetTargets` before this mod edits the target list, then reduced by the distance the locomotive has travelled since. `sigDistM` is still the distance in the list the engineer acts on, which includes this mod's edits (`SpeedReductionLeadSeconds` moves lower limits closer by speed x lead, about 40 m at 25 mph). `travelM` is the cumulative distance travelled by the locomotive since logging began, so two rows (or the signal flip and the emergency stop) can be compared by distance as well as by time.
- Why: in the Sylva West runs the signal flips from Approach to Stop about 4 s ahead of a train doing 25 mph, and the logged distance there was the shifted value, not the game's. `sigRawM` shows the true distance at the flip, so a game fault and a mod effect can be told apart from the CSV alone. A quick check without a new build: set `SpeedReductionLeadSeconds` to 0 in `Settings.xml`; then `sigDistM` and `sigRawM` should agree.
- Self-check: the "Signal logging" feature now also needs `AutoEngineer.SetTargets(Targets)` and the SetTargets patch, which captures the raw distance.
- Behaviour is unchanged.

## 2.2.1
- Logger: new column `sigMastM` in the main CSV and in `signals_*.csv`: the straight-line distance (3D) from the locomotive's centre to the tracked signal's mast. It does not depend on the planner, so comparing it with `sigDistM` (the AI's own distance) shows how far off the AI's distance is when a signal drops. The AI measures from the head of the train, so expect `sigMastM` to read up to about half a locomotive length more.
- Logger: reading a signal's shown aspect (`CTCSignal.LastShownAspect`, internal in the game) goes through reflection, as in the automatic compile fix to 2.2.0 (e1f8670).
- Behaviour is unchanged.

## 2.2.0
- Logger: signal events. With `LogSignals` on (default; needs `LogEnabled`) a new file `logs\signals_*.csv` gets one line each time the signal an engineer is tracking, or the aspect it shows, changes: game time, wall-clock time (matches `Player.log`), locomotive, event (`seen`, `aspect`, `next`, `passed`), signal id and name, the aspect before and after, speed, the distance to the signal, the first target and the full target list. It is checked every physics tick and also while the train stands still. The main CSV gets three columns, `sigId`, `sigAspect` and `sigDistM`. This is for catching a signal that drops from Approach to Stop while a train is still approaching it (reported for Sylva West eastbound on 0.6.1: Approach, then Stop 4-5 s later, then the game's emergency stop from about 25 mph).
- New setting `ApproachNoNextSignalMph` (default 25, which is what the game does, so nothing changes). When the game finds no signal after an Approach signal it sets 25 mph there; a lower value (for example 15) lowers that limit so the AI slows sooner for a Stop signal it cannot see. Only ever lowers; 25 or more, or below 5, change nothing.
- Self-check: new feature "Signal logging", and the signal-braking feature also covers the new setting.
- Known, not changed: the main CSV skips rows while the train is standing still, which is why a stop at a red signal shows as a gap in the log (the 250 s hole at 2509-2760 s in the 28 Oct run). The signal log is not affected.
- Known, not changed: the game's `EmergencyStop` (target distance below -3 m on a stop target) sets the consist's velocity to 0 outright, so a Stop signal that appears closer than the braking distance ends in a dead stop whatever the AI does.

## 2.1.0
- Gentle direction-change stop: changing direction on a moving train leaves the engineer with no speed order and no targets, and it stops at the game's maximum brake application (a 28 mph train stopped in 143 m). While the train is moving with no speed order and nothing ahead, the brake limit the planner uses (`TrainBrake.CalculateMaxEffectiveApplication`) is capped at `DirectionStopBrakeLimit` (default 0.15, about 13 psi; 0 = off). The cap ends when a target or speed limit appears again, or below 2 mph.
- Planner weights: five multipliers (`PlanOverspeedScale`, `PlanUndershootScale`, `PlanUndershootDeadbandScale`, `PlanCeilingScale`, `PlanIndependentUseScale`) scale the rollout controller's score weights through a postfix on `RolloutController.WeightsFor`. All 1 (the game's values) by default.
- Logger: new columns `maxApp`, `maxAppRaw`, `capActive` (the brake limit, before and after the cap) and, with `LogDecisions` on (default), `plan`, `planCost`, `planHoldCost`, `planAgeS` and `planRoots` (the controller's latest decision, its cost, the cost of holding, how old that decision is, and the best cost of each first action).
- Self-check covers the new targets (two new features, "Gentle direction-change stop" and "Planner weights", plus "Decision logging").

## 2.0.1
- Logger: the tender coal and water columns (`fuelQty`, `waterQty`) were blank on 0.6.0 because load identifiers there carry the pack prefix (`rr/coal`, `rr/water`); both forms are matched now.
- Logger: a short lock on the CSV (OneDrive sync, a viewer) no longer drops rows. The file is opened with shared access, and rows that fail to write are held and written ahead of the next row (up to 6000), with one warning in the game log.

## 2.0.0
- Now a mod for the game's built-in loader (Railroader 0.6.0 and later) instead of Unity Mod Manager: asset-pack `Info.json` (`exp232/autoengineerbrakefix`, requires `rr/game >=0.6.0`), entry point `ModEntryPoint` (IModEntryPoint), built for .NET Framework 4.7.2 against `Railroader.dll` and `Railroader.Modding.dll`. Harmony is no longer supplied by UMM, so `0Harmony.dll` ships in the mod folder.
- Settings live in `Settings.xml` in the mod folder (same layout as the UMM file, read at start-up). There is no in-game settings panel for now.
- Start-up self-check: before patching, every method, field and property each feature relies on is looked up with the exact signature used. A feature with a missing target is switched off (in memory only) and the rest still load; each patch class is applied on its own. One summary block goes to the game log: mod and game version, each feature's state (enabled, disabled in settings, or disabled with what was not found), the patched-method count against the expected count, and the effective settings.
- 0.6.0 added a static overload of `AutoEngineer.CalculateLookaheadDistance`; the planning patch and the logger now pick the instance overload explicitly.
- 0.6.0 removed `brakeErrorPower`, `trainBrakeReleaseBelowOutput` and `paddingForSpeedMph` from `AutoEngineerConfig`; they are read by reflection with the existing no-config fallbacks.
- Known: 0.6.0 replaced the auto-engineer's PID speed loop with a rollout controller. The brake-drag fix, throttle smoothing, holds while slowing, residual braking and stall guard hook that PID loop, so the self-check reports them as disabled on 0.6.0 until they are reworked.

## 1.13.1
- Stall guard: switching the engineer's direction or mode (Road, Yard, Waypoint) while a stall is latched now clears it, so you no longer have to switch the engineer off and on. The mode and direction are noted when the stall latches; direction is read from the sign of the speed limit, which the planner signs by direction of travel.

## 1.13.0
- Brake with the bleed-down in mind. A long train's brake cylinders drain slowly after a release (about 2 psi/s above 30 psi, 0.4-0.9 psi/s below), and until they are empty they keep slowing the train: roughly psi squared / 60 mph on a 52-car train. The stock logic ignores that, so a 5 mph reduction became 9-12 mph under the limit in the 1.12.0 log whenever the brake went past 0.33. While slowing for a lower limit (and 45 s after), the train brake is now released as soon as the cylinders will carry the train the rest of the way to the limit (within 0.5 mph, adjustable), and a new application is held off until they no longer do. Not used near a stop, or while the train is gaining speed (a descent). Settings: on/off, the divisor (60) and the margin.
- Logger: two new columns, `resMph` (speed the cylinders will still take off) and `resNeedMph` (reduction still needed), to tune the divisor.

## 1.12.1
- Stall guard, can't-start trigger: no longer fires on a train that is still gaining speed. The 1.12.0 log showed it cutting a 52-car train creeping to a waypoint (0.05 to 0.5 mph in 10 s) and a 72-car train breaking away at 0.03 mph/s. A gain of more than 0.15 mph from the slowest point now restarts the clock, so it only fires on a train that is truly not moving up.

## 1.12.0
- Starting resistance now has a standing-time option (on by default when starting resistance is on): a car that has only just stopped keeps part of its oil film and starts easier (default 40% of the full drag), settling back to the full drag over about 10 game minutes (both adjustable). Uses the game clock, so it follows pause and time acceleration. It is not saved: cars count as fully settled when a save is loaded.
- Default fade for starting resistance is now 2.5 mph (was 1.5).

## 1.11.1
- Stall guard: the throttle no longer reopens after the stall is declared. The throttle glider kept easing the lever toward its last (full) target, so the engine pulled against the brakes for about a second. The glider now stands down while the guard holds.
- Stall guard: the speed threshold is now under 4 mph (was 6), still after 10 s at full throttle on a 1% or steeper climb without gaining speed.
- Stall guard, second trigger: a train that cannot get moving at all (under 0.5 mph, throttle 50% or more, brakes off, any grade, for the stall time) is held the same way, with its own announcement ("We can't get this train moving..."). It runs every frame instead of in the throttle PID, which does not run during the engineer's start-up state.
- Stall guard: the brakes go on in two stages. The locomotive brake is full at once and the train brake is 60% while the train is still moving, then full once it has been still for a second (or after 8 s). This replaces the instant 100% application.

## 1.11.0
- New, off by default: starting resistance. The game's rolling resistance is the Davis equation, which only covers a moving train (about 1.6 lb per ton at 0 mph; real plain-bearing cars need 5-10). The option adds a standing-start drag (default 5 lb per ton, fading out with a 1.5 mph time constant) to the game's own retarding-force sum, so heavy trains start slower and marginal grades are harder to start on. Settings under "Train resistance".
## 1.10.0
- README now documents speed limits, the stall guard and realistic fuel use (no burn while the throttle is closed, on purpose).
- Lower speed limits (all speeds were compared signed, so the 1.9.0 short-zone cap never worked while running in reverse). Replaced by: no power while a lower limit is in sight (anywhere in the planner's lookahead) and the train is at or above that speed; power returns once it is a mph under it. Setting: "No power while a lower speed limit is in sight".
- Lower limits are treated as starting 6 s of travel sooner (adjustable): braking begins earlier and is lighter, and the speed the brakes keep bleeding off after release lands on the limit instead of under it. Stops and signals' stop targets are not shifted.
- The train brake is released when the speed 3 s ahead (adjustable) reaches the target, not when it is already there.
- Stall guard: full throttle, under 6 mph, climbing 1% or more and not gaining speed for 10 s is declared a stall. The throttle shuts, the brakes are held, the start-up routine is skipped, and the engineer announces it ("Stalled on grade"). Lasts until the engineer is switched off and on. The game has no stall check; before this, the AI cycled between full throttle and light braking while rolling back.
- Waypoint and Yard modes keep the game's own stopping accuracy: the stay-stopped and stop-line fixes now apply to Road mode only.
- Removed the 1.9.0 timer-based "skip short higher zones" setting.
## 1.9.0
- Short higher zones: when a lower speed limit is due within 60 s of travel (adjustable, 0 = off), the train no longer accelerates for the higher limit in between (a 400 m stretch of 45 mph inside 35 mph track made the AI go to full throttle and then brake). A train already above the lower speed is left to the stock braking curve.
- Coasting band: a new brake application on a steady limit now waits until the train is 1.0 mph over (adjustable, 0 = stock), so 34 = power off, 35 = coast, 36 = brake. Slowing for a lower limit or stop is unaffected.
- After a brake release the throttle now opens as soon as the speed the train is heading for (3 s ahead) is under the setpoint, instead of waiting until it is 2 mph under (that let the train undershoot a 30 mph zone to 27.8).
## 1.8.2
- Realistic fuel now depends on cutoff: steam per horsepower-hour = rate x (1 + 0.5 x (cutoff - 0.30)), so the shorter-cutoff option saves fuel again. New "Cutoff effect on steam" slider (0 turns it off). Default steam rate 21.5 keeps the example run at about 112 lb of coal per 1,000 gross ton-miles with the shortened cutoff.
## 1.8.1
- Realistic fuel: default steam rate raised from 17 to 20 lb per indicated hp-hour. On a 2,591-ton, 12-mile run this gives about 112 lb of coal per 1,000 gross ton-miles (17 gave 88, below the real-world range).
## 1.8.0
- New, experimental and off by default: realistic coal and water use. Steam is now steam rate (17 lb per indicated hp-hour) x the engine's own power, and coal follows from an evaporation curve, so fuel per horsepower stays realistic at every speed (the game's own figures are about right at 10-17 mph and far too high at 35-40 mph). Settings under "Fuel use".
- The logger now writes a separate steam_engine_<loco> file for each steam locomotive in play (the config dump only covered the first one).
## 1.7.5
- Diagnostics for a fuel-use comparison: the config dump now lists the steam engine's numbers (heating surface, boiler pressure, cylinders, estimated grate area, ...), and the CSV log has teLbf, waterGps and coalLbs columns (tractive effort in lbf, water in gal/s, coal in lb/s). No behaviour change.
## 1.7.4
- Default throttle smoothing is now 1.6 s. Author set. README rewritten.
## 1.7.3
- Stopping at a signal/stop target: the AI used to treat a train stopped 1-3 m short of its target as "stopped but should be moving" and ran its start-up routine, creeping past the signal. The contextual target speed is now 0 within 2.5 m of a stop target, so the AI keeps the train stopped. Setting: "Stay stopped at a stop signal or stop target".
## 1.7.2
- Throttle bursts between brake pulses are now also suppressed when cruising at the limit on a gentle downhill (while the brake is on or was applied in the last 10 s), unless the train is clearly under the setpoint.
- Brake holding only applies to light applications (up to 2 notches) and with a smaller margin, so the train no longer overshoots 3 mph under the target and then needs throttle (seen on the way down to a stop).
- No throttle within 3 m of a stop target: the planner's speed curve never reaches 0, so the AI used to creep past a signal it had just stopped at.
- The throttle hold now works down to 1.5 mph (was 3).
## 1.7.1
- New: while slowing for a falling target the train brake is no longer released the moment the train dips a hair under the setpoint; it stays applied until the train is clearly under the target. Cuts the 0/1/2-notch brake flicker on the way down to a stop. Setting: "Keep the brake applied while slowing...".
## 1.7.0
- New: after passing an Approach signal the 25 mph limit is kept ("Approach Hold" target) until the next signal is registered, so the train no longer speeds up in the gap.
- New: while slowing for a falling target (stop, signal, speed drop) the throttle stays closed unless the train drops clearly below the target. Removes the throttle bursts between brake pulses on the way down to a stop. Applies above 3 mph.
## 1.6.0
- Signals: the AI now reacts to a signal's aspect from a configurable distance (default 500 m; the game uses 200 m), and the Approach speed limit is applied at the signal instead of "right now". Together these remove the full-effort brake application at Approach signals. Settings under "Signals".
## 1.5.0
- New experimental planning sliders (stock by default): look-ahead distance multiplier, and assumed braking when planning (start slowing earlier and brake more gently for known targets).
- Logger: new columns lookaheadM and targets (every target the AI knows about, "mph@metres:reason").
## 1.4.5
- New: when the train is over the setpoint and the brake is on (or clearly over), the throttle closes at once instead of stepping down 0.25 per half second, removing the throttle/brake overlap on speed-limit drops. Setting: "Close the throttle at once when overspeed needs the brake".
## 1.4.4
- After the start-up routine hands over, the throttle holds at its 50% until the speed controller catches up, instead of dipping toward 25% first.
## 1.4.3
- Throttle smoothing and glide now reach the target in finite time instead of creeping the last few percent (97% to 100%).
## 1.4.2
- Smooth handover from the AI's start-up routine: the throttle no longer drops from 50% to 25% when the speed controller takes over; it eases from the lever's actual position.
## 1.4.1
- Throttle smoothing now steps aside at the same overspeed margin as the brake fix, so the throttle can no longer stay open while the brake applies (seen as 1% throttle/brake overlap in a 45 mph run).
## 1.4.0
- New: throttle glide (on by default). Between the auto-engineer's half-second updates the lever moves smoothly (about 20 updates a second) toward the smoothed target. Stands down if anything else moves the throttle.
## 1.3.0
- New: throttle smoothing (on by default, 2.0 s). Low-pass filter and rate limit on the auto-engineer's throttle; real overspeed bypasses it.
## 1.2.0
- Shorter-cutoff option is now on by default (3% power tolerance), no longer experimental.
- New: stock cutoff is used on steep climbs (default 2.0% uphill or more, eased in over the last 0.5%), judged from the grade under and just ahead of the train.
## 1.1.0
- Experimental shorter-cutoff option (off by default): picks the shortest cutoff within a power tolerance of the stock choice. Can only shorten the stock cutoff.
## 1.0.0
- Renamed from AEBrakeLogger. Logging and fuel logging off by default. Attaches to engineers already running when enabled.
- Brake fix for train brake and locomotive brake with adjustable overspeed margin.
