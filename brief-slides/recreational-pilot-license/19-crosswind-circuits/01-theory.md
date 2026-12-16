---
marp: true
theme: open-aviation
title: Crosswind Circuits — Theory
license: CC-BY-SA-4.0
header: Crosswind Circuits — Theory Brief
---

<!-- _class: lead -->

# Crosswind Circuits

_CASA Recreational Pilot License (Aeroplane) — CASA Sample Syllabus Lesson 19, Theory_

All text and presenter notes in this briefing are licensed under [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [More info](https://openaviation.solutions/licensing)

<!--

This theory session covers crosswind technique from take-off through to the after-landing roll, and the method for correcting drift during landing. The pre-flight brief and air exercise build directly on this content.

It pairs with a pre-lesson workbook the student completes beforehand (self-study videos and reading with fill-in questions) covering the crosswind limits (the POH's maximum demonstrated crosswind, the school's limits and their personal limit), reading the windsock, working out the crosswind and headwind components with the clock code, and the control positions for taxiing in a strong wind. Confirm it's done at the start: this deck builds on it rather than re-teaching it. If it wasn't done, allow extra time (see the note on the workbook slide).

-->

---

# What happens when the wind isn't aligned with the runway?

![right medium A person rowing a boat across a flowing river, angling the boat upstream to reach a point on the far bank — an everyday example of correcting for drift.](/brief-assets/recreational-pilot-license/19-crosswind-circuits/rowing-across-river.png)

- Have you ever found yourself trying to walk in a straight line with a strong wind pushing you sideways?
- Or perhaps swimming or rowing across a flowing river towards a point on the other side?
- What do you have to do, to ensure that you move in a straight line towards your destination?

> What happens if you **don't account for that drift** and just walk, swim or row directly towards your intended destination?

<!--

Draw the everyday parallel out of the students first: leaning into the wind while walking, or angling upstream while swimming or rowing, are all instinctive drift corrections. That instinct is exactly what we apply on final.

-->

---

# What happens when the wind isn't aligned with the runway?

<youtube-video shorts video-id="0Z7LYsIuqsc" class="right"></youtube-video>

- Without any correction, an aeroplane on final with a cross-wind **also drifts sideways across the ground**
- Just like the row-boat, the aeroplane has to point upstream (upwind in this case) to travel the intended straight path.
- Watch how this aeroplane landing at Gatwick airport in England manages to fly straight down the runway centre-line.
- What do you notice about the landing itself?

<!--

Notice how the plane *must* orient itself down the centreline when it rolls.

How could we help the aeroplane suffer less stress during the landing?

-->

---

# What happens when the wind isn't aligned with the runway?

<youtube-video shorts video-id="0Z7LYsIuqsc" class="right"></youtube-video>

- Without any correction, an aeroplane on final with a cross-wind **also drifts sideways across the ground**
- Just like the row-boat, the aeroplane has to point upstream (upwind in this case) to travel the intended straight path.
- Watch how this aeroplane landing at Gatwick airport in England manages to fly straight down the runway centre-line.
- What do you notice about the landing itself?

> Crosswind technique exists to ensure the aircraft is **tracking straight down the runway** at the moment of touchdown — every time.

<!--

The key message: we already correct for crosswind on downwind and base in every circuit — today we make those corrections deliberate and precise at the moment when they matter most.

-->

---

# Theory Lesson Overview

<briefing-overview plane-position="0" controls-start>
  <briefing-topic label="Objectives&#10;&amp; Workbook" time="5"></briefing-topic>
  <briefing-topic label="Headwind vs&#10;Crosswind Circuits" time="4"></briefing-topic>
  <briefing-topic label="Component&#10;&amp; Taxiing" time="5"></briefing-topic>
  <briefing-topic label="Crosswind&#10;Circuits" time="12"></briefing-topic>
  <briefing-topic label="Recap" time="3"></briefing-topic>
</briefing-overview>

<!--

About 29 minutes, within the 0.5 hr long briefing. The limits, the windsock, the crosswind arithmetic and the taxiing control positions are in the workbook, so the live time goes on the technique.

-->

---

# Learning Objectives

By the end of this session, our aim is to be able to:

- **Identify** the crosswind limits that apply to us — the POH's maximum demonstrated crosswind, the school's limits and your personal limit — from your workbook
- **Approximate** the crosswind component for a given wind direction and speed, with the clock code
- **Describe** the method for correcting drift on approach and landing: crab, then align in the flare
- **Explain** the correct crosswind technique for each phase: taxi, take-off roll, lift-off, approach, touchdown, and landing roll
- ~~**Demonstrate**~~ **First experience of** taxiing, take-off, circuit and landing in a crosswind

---

# First — your workbook

- What is our aeroplane's **maximum demonstrated crosswind**, and what does "demonstrated" mean? What's the school's limit for you, and your own for today?
- The windsock is about **half out**, at **30°** to the runway: roughly how much crosswind?
- Clock code: **20 kt** at **45°** to the runway. How much crosswind, and how much headwind?
- Taxiing with a **quartering tailwind** from the left: where are the control wheel and the elevator?
- Any questions about the workbook?

<!--

This is the revision element for the workbook. Confirm it was actually completed and clear up anything that didn't land before moving on. Keep it brisk, drawing answers out of the student rather than reading the workbook back to them.

Answers to listen for: the POH figure for your aeroplane, and that it's what was shown to be controllable in certification flight testing (AFH pp. 9-18 and 9-19; the FAA standard has it demonstrated in 90° crosswinds up to 0.2 × the stall speed in the landing configuration). Know how your POH words it, and your school's limits, before the lesson. If the crosswind is beyond any of the three limits: another runway more into wind, wait for the wind to change, go to another aerodrome, or don't go. Emphasise: setting a personal limit is good airmanship, not weakness; the pre-flight brief sets today's.

Windsock: half out is about 15 kt, and at 30° to the runway half of it is crosswind, so about 7–8 kt (VFRG pp. 89 and 90). A windsock swinging rapidly in direction or angle means gusts, to be treated with caution: the crosswind isn't constant, and a gust can push the aeroplane sideways in the flare, so it's a day to have the go-around ready. Ask, too, whether the windsock agrees with the AWIS or ATIS wind, and which side the crosswind is from for the runway in use.

Clock code: 45° is three-quarters, so about 15 kt of crosswind (exactly 14); for the headwind, the clock code on 90° − 45° = 45° is also three-quarters, about 15 kt (exactly 20 × cos 45°, 14 kt). The workbook teaches the headwind on 90° − θ. Over 90° the wind is from behind: the crosswind is the clock code on 180° − θ, and the tailwind is the clock code on θ − 90°. This follows from the formulas (sin θ = sin(180° − θ), and −cos θ = sin(θ − 90°)) rather than from the PHAK's or AFH's component charts, which stop at 90°.

Workbook topic 3 Q3 (runway 17/35, wind from 100° at 12 kt): for runway 35 the angle is 110°, so the crosswind is the clock code on 70°, all of it, about 12 kt (exactly 11.3), and the tailwind is the clock code on 20°, a third, about 4 kt (exactly 4.1). For runway 17 the angle is 70°, so the crosswind is the same 11.3 kt, from the left, and the headwind is the clock code on 90° − 70° = 20°, a third, about 4 kt (exactly 4.1). Runway 17 is the one to use, with a headwind rather than a tailwind. Both crosswinds are the same, about 11 kt, so whether it is within your aeroplane's figure is the student's check against topic 1. Watch for a tailwind of 4 kt wrongly given as 12 kt, which comes from reading 180° − θ as the tailwind angle.

Taxiing (AFH Figure 2-15, nosewheel aeroplane): a quartering tailwind from the left — control wheel to the right, away from the wind, and elevator down (control forward). The taxiing slide in the next section practises the four cases.

If the workbook wasn't done, take a few extra minutes here to cover it verbally rather than skip it — the slides ahead assume it.

-->

---

# Waypoint 1 — Revision

<briefing-overview plane-position="0" controls></briefing-overview>

<!-- Click Direct-To to arrive at Revision. -->

---

# What we know from circuits so far

From previous lessons, we already correct for wind in parts of every circuit,
but usually we've been taking off and landing into wind. Any correction has
been limited to:

- **Crosswind leg** — adjust heading to track square across the runway
- **Base leg** — adjust heading to track square towards the centreline, and then
- **Base to final turn** — adjust the turn to intercept the centreline from the correct angle

In most circuit lessons, the wind has been light and roughly aligned with the
runway. So before we look at cross-wind, **let's look at a strong wind straight
down the runway**.


<!--

The student may have already taken off directly into a strong wind and had to counter
drift during crosswind and base. This is to jog the memory and provide a scaffold for
adding the cross-wind drift corrections.



-->

---

# Where does drift correction apply when into wind?

<circuit-diagram
  height="550px"
  runway="35"
  vertical-exaggeration="2"
  show-help="false"
  wind-from="350"
  wind-speed="30"
>
  <circuit-path
    label="Into-wind circuit"
    color="#3b82f699"
    points="0,0,1; 700,0,1; 2000,0,175; 2000,-1000,305; -1500,-1000,305; -1500,0,180; 0,0,1"
    segment-labels="0:Take-off roll; 1:Upwind; 2:Crosswind — allow for drift; 3:Downwind · 1000 ft; 4:Base — allow for drift; 5:Final"
  ></circuit-path>
</circuit-diagram>

<!--

Orbit the scene and point out the wind arrow running straight down runway 35.

Walk the student around the circuit: on upwind, downwind and final the aircraft is aligned with the wind, so it tracks straight with no heading offset. On the crosswind and base legs the wind is now 90° across the track — that is exactly where we already crab to hold a square ground track.

Today's lesson extends that same instinct to the take-off, approach and landing roll, where the wind is across the runway itself.

-->

---

# What changes in a crosswind circuit?

For this lesson, we're considering the case where the **crosswind component is significant** — so it won't just be affecting our cross-wind and base legs of the circuit, but also our upwind and final (take-off and landing). Our corrections become more deliberate, and require some technical differences at the threshold and on the roll.

| Phase | Crosswind correction |
|-------|---------------------|
| **Take-off roll** | Into-wind aileron; maintain centreline with rudder |
| **Lift-off** | Establish crab angle immediately to track centreline |
| **Crosswind / downwind** | Heading offset to compensate; tighter or wider turns to stay square |
| **Base** | Anticipate early or late turn depending on cross-wind |
| **Final** | Crab to hold extended centreline |
| **Threshold → touchdown** | Aircraft aligned with runway; upwind wheel first |
| **Landing roll** | Progressive into-wind aileron; prevent weathervaning with rudder |

<!--

Draw this as a quick sketch on the whiteboard if helpful: the runway, the wind arrow, and where corrections are applied.

-->

---

# Where does correction apply in a direct crosswind?

<circuit-diagram
  height="550px"
  runway="35"
  vertical-exaggeration="2"
  show-help="false"
  wind-from="270"
  wind-speed="30"
>
  <circuit-path
    label="Direct crosswind circuit"
    color="#3b82f699"
    points="0,0,1; 700,0,1; 2000,0,175; 2000,-1000,305; -1500,-1000,305; -1712,-912,300; -1800,-700,285; -1733,-350,245; -1550,-94,205; -1300,0,190; 0,0,1"
    segment-labels="0:Take-off roll — into-wind aileron; 1:Upwind — crab into wind; 2:Crosswind — headwind, hold heading; 3:Downwind — crab to hold spacing; 6:Base — tailwind; turn early; 9:Final — crab to maintain centreline; 10:upwind wheel first"
  ></circuit-path>
</circuit-diagram>

<!--

Contrast this with the into-wind circuit two slides back: the wind is now almost square across runway 35, so every leg needs work. The take-off and landing roll along the runway feel the full crosswind — into-wind aileron and rudder to hold the centreline. Upwind and final need a crab to hold the extended centreline. The crosswind leg is now into a headwind while the base leg has a tailwind, so the base turn comes up fast and must be anticipated to avoid overshooting final. On downwind the crosswind pushes the aircraft toward the runway, so crab into wind to hold circuit spacing.

This is the same strong wind as the into-wind slide, just rotated 90° — a deliberately strong example so the corrections are obvious. A direct crosswind this strong would, of course, exceed the limits from the workbook.

-->

---

# Waypoint 2 — Component & Taxiing

<briefing-overview plane-position="1" controls></briefing-overview>

<!-- Click Direct-To to arrive at Component & Taxiing. -->

---

# Estimating the Crosswind — the Clock Code

<crosswind-clock
  height="540px"
  runway="35"
  show-help="false"
  wind-from="320"
  wind-speed="20"
></crosswind-clock>

<!--

From the workbook: the student has worked through the clock code and the sine values (topic 3), and been given the link to this same component. Use it here as a quick check, with the student calling the answers.

Drag the dial to set the wind direction and use the slider for strength. Set the angle to 15°, 30°, 45° and 60° in turn and let the student read the clock estimate before revealing the exact sine value. Note how the clock over-reads at the larger angles — the safe way to be wrong, since it plans for slightly more crosswind than there really is.

Today's wind — 20 kt from 320, about 30° off runway 35 — gives a clock estimate of half, i.e. 10 kt of crosswind, which is exactly right (sin 30° = 0.5).

-->

---

# Why the Crosswind Component Matters

Without correction, a crosswind causes **drift** — the aircraft tracks sideways over the ground while pointing at the runway:

- On final, the aircraft moves sideways across the ground even though it appears to fly toward the runway
- At touchdown, if the drift is uncorrected, the aircraft contacts the runway with **lateral velocity** — side-load on the undercarriage
- During the landing roll, the tendency to **weathervane into wind** increases as speed falls and rudder becomes less effective

The crosswind component tells us **how much** correction we need and whether conditions are within our limits.

<!--

Reinforce: the same crosswind that causes a gentle drift correction on downwind is the same wind that causes a sideways thump at touchdown if uncorrected on final.

-->

---

# Taxiing in a Strong Wind — Your Turn

From your workbook: hold the controls in the right position for the wind the whole time you taxi, and change them as you turn.

- Your instructor calls a wind — **quartering from ahead or behind, left or right** — and you set the **control wheel** and **elevator**
- Which case is the dangerous one, and why?
- Which way will the aeroplane try to turn, and what do you steer with?

> Keep the upwind wing held down and stop the wind getting under the tail.

<!--

Use a physical 3D model to help work through these.

Answers (AFH pp. 2-19 and 2-20, Figure 2-15, nosewheel aeroplane): quartering headwind — control wheel into the wind (upwind aileron up), elevator neutral; quartering tailwind — control wheel away from the wind (upwind aileron down), elevator down (control forward). The quartering tailwind is the dangerous case: the wind can get under the tail and the wing and nose the aeroplane over. The aeroplane tends to weathervane into wind; steer with rudder and nosewheel steering, using the brakes only as needed, and taxi slowly. Some types have no nosewheel steering and are turned with the brakes (AFH p. 2-20); check your own aeroplane, and accept that answer from a student who flies one.

Call out a few wind scenarios and have the student physically move the control wheel to the correct position, then set the controls before releasing the brakes. The control-position rules matter most in gusty, strong conditions and for high-wing types.

-->

---

# Waypoint 3 — Crosswind Circuits

<briefing-overview plane-position="2" controls></briefing-overview>

<!-- Click Direct-To to arrive at Crosswind Circuits. -->

---

# Crosswind Take-off

During the take-off roll:

1. **Before power application** — apply **full into-wind aileron** to prevent the upwind wing from lifting
2. **During the roll** — use **rudder to maintain centreline**; hold the aircraft firmly on the ground with slight forward column pressure until flying speed is reached
3. **As speed builds** — **gradually reduce aileron** as control effectiveness increases
4. **Lift-off** — fly off cleanly and positively at a **slightly higher speed** than normal; do not force it off early while still drifting sideways
5. **After lift-off** — **establish a crab angle** into wind immediately to track the runway centreline extended

> Do not let the downwind wing contact the runway. If the upwind wing lifts, apply more aileron promptly.

<!--

AFH Ch 6: the crosswind take-off requires anticipation. The into-wind aileron is at maximum before the roll begins, reducing progressively as the control surfaces become effective.

The reason for not forcing early lift-off: if the aircraft lifts off while still drifting sideways, the main gear contacts the runway with a side-load when it settles back — which can cause a collapse.

-->

---

# The Crosswind Take-off Path

<circuit-diagram
  height="550px"
  runway="35"
  runway-length="2500"
  vertical-exaggeration="2"
  wind-from="270"
  wind-speed="30"
>
  <circuit-path
    label="Crosswind take-off"
    color="#3b82f699"
    points="0,0,1; 550,0,1; 1100,0,1; 1650,0,1; 2100,0,70; 2600,0,150"
    segment-labels="0:1 · Into-wind aileron; 1:2 · Rudder on centreline; 2:3 · Ease off aileron; 3:4 · Lift off positively; 4:5 · Crab into wind"
  ></circuit-path>
</circuit-diagram>

<!--

Orbit the scene and walk the five points from the previous slide along the ground track: the roll is drawn out so points 1–3 (aileron, rudder, easing aileron) are spread along it, then the positive lift-off, then the crab established into wind to hold the centreline extended up the upwind leg.

The track stays on the centreline throughout — the crab shows as the aircraft's heading offset into wind, not as a sideways drift off the runway.

-->

---

# Correcting Drift on Final

We learn **one method** first — **crab, then align in the flare:**

1. **Down final** — hold a **crab**: nose into wind, wings level, tracking straight down the extended centreline
2. **In the flare** — with **rudder**, swing the nose to align with the runway
3. **At the same time** — **lower the upwind wing slightly** to hold the centreline and stop the drift
4. **Touchdown** — settle gently onto the **upwind main wheel first**, tracking straight down the runway

> Master this one method thoroughly. The pure crab and pure wing-low variations are built on the same basis — we can look at those once this is solid.

<!--


-->

---

# The Crosswind Landing Path

<circuit-diagram
  height="550px"
  runway="35"
  runway-length="2500"
  vertical-exaggeration="2"
  show-help="false"
  wind-from="270"
  wind-speed="40"
>
  <circuit-path
    label="Crosswind landing"
    color="#3b82f699"
    points="-1800,-500,230; -1400,0,190; -650,0,60; -300,0,30; -90,0,4; 0,0,1; 700,0,1; 1500,0,1"
    segment-labels="1:1 · Crab down final; 3:2 · Align with rudder; 4:3 · Lower upwind wing; 5:4 · Upwind wheel first"
  ></circuit-path>
</circuit-diagram>

<!--

The path starts at the end of base, before the turn onto final. Orbit so the student sees the crab clearly: down final the nose is offset into wind while the track stays on the extended centreline. In the flare the nose swings straight with rudder and the upwind wing drops slightly, so the aircraft settles onto the upwind main wheel first, tracking straight down the runway.

Points 2 and 3 happen together in the flare — they are drawn close to the threshold for that reason.

-->

---

# Aligning: Earlier at First, Later with Practice

*When* you transition from crabbing to align with the runway and lower the wing  changes as your skill grows:

- **Early on** — align a little **earlier**, higher in the flare. Because you are aligned sooner, **lower the upwind wing** to hold the extended centreline while you settle onto the upwind wheel.
- **With practice** — align at the **last moment**, just as the wheels touch. There is then almost no time to drift, so you need **little or no wing-low** at all.

The earlier you remove the crab, the more the **wing-low does the drift-correcting**; the later you remove it, the less you need. Both are the *same* method — only the timing changes.

<!--

This is the key mental model for the student: it is one continuous technique, not a menu of choices. A beginner naturally straightens up early (it feels safer than holding the crab into the flare), so give them the wing-low to compensate and keep the aircraft on the centreline. As their timing sharpens, the alignment moves later and the required bank shrinks toward zero — at which point they are, in effect, flying the pure crab-and-kick.

Frame the "pure crab" and "pure wing-low" of the textbooks as the two ends of this one spectrum, so the student doesn't think they've been taught something different from the books.

The crab standard in transport-category jets is the late-alignment end (a 5° bank on a B737 final would put an engine nacelle close to the runway). The Australian Flight Instructor Manual prefers the crab; the wing-low and combinations are also fine.

-->

---

# One Thing to Watch: Removing the Crab

The **critical moment** is taking the crab off:

- If the crab is **not removed** by touchdown, the aircraft lands **sideways** — a side-load on the undercarriage
- If it is removed **too early without wing-low**, the aircraft begins to drift sideways again resulting in a side-load on the undercarriage during touchdown (and possibly drifting off the runway)
- The fix is the pairing above: **align with rudder, and add the matching wing-low** to hold the centreline until the upwind wheel touches

> "Align with rudder" — not "straighten up." The nose comes to the runway heading; the drift is stopped by the wing.

<!--

The single most common early error is straightening up too early with wings level, then drifting. The second is holding the crab all the way to the wheels (landing sideways). Both are solved by teaching the rudder and aileron as a coordinated pair in the flare, timed to touchdown.

-->

---

# Touchdown and the Landing Roll

**At touchdown:**

- The **upwind main wheel** touches first; hold the slight into-wind bank until the other wheel settles
- The aircraft must be **tracking straight down the runway** — no sideways movement at the moment of contact

**During the landing roll:**

- **Maintain centreline with rudder** — the aircraft will try to weathervane into wind as it slows
- **Increase into-wind aileron** as speed falls — aerodynamic effectiveness decreases, so more aileron is needed until **full into-wind aileron** by taxi speed
- Use **brakes as needed** to maintain directional control

> Loss of directional control on the landing roll is the **most common cause of runway excursions** in crosswind operations — the technique continues until the aircraft is stopped.

<!--

The weathervaning tendency increases as speed falls: the fin loses effectiveness while the aircraft's tendency to point into the wind remains. This is the moment most crosswind accidents occur — well after the runway threshold has been crossed and the technique feels "done."

-->

---

# Flap Selection in a Crosswind

In a strong crosswind, consider using **less flap than usual** (or none):

- Reduces the likelihood of being **ballooned sideways** in the flare
- Gives a slightly higher approach and touchdown speed, improving control authority when it matters most
- Check your aircraft's **POH** for specific guidance — some types give explicit crosswind flap limits

<!--

Less flap is a trade-off: a faster, flatter approach with more positive control versus a longer landing roll. For early crosswind training, reduced flap keeps the aircraft more responsive at the moment it matters most. Always defer to the POH where it gives an explicit limit.

-->

---

# Waypoint 4 — Recap

<briefing-overview plane-position="3" controls></briefing-overview>

<!-- Click Direct-To to arrive at Recap. -->

---

# Summary

| Topic | Key principle |
|-------|--------------|
| **Crosswind limits** | |
| **Crosswind component** | |
| **Taxiing** | |
| **Correcting drift** | |
| **Landing roll** | |

---

# Summary

| Topic | Key principle |
|-------|--------------|
| **Crosswind limits** | Check all three: the POH's maximum demonstrated crosswind, the school's limits, and your personal limit |
| **Crosswind component** | Wind speed × sin(angle to runway); or the clock code, or a crosswind component chart |
| **Taxiing** | Control wheel into a quartering headwind, away from a quartering tailwind; taxi slowly |
| **Correcting drift** | Crab down final; in the flare align with rudder and drop the upwind wing slightly; upwind wheel first |
| **Landing roll** | Progressive into-wind aileron; rudder to prevent weathervaning; technique continues until stopped |

---

# Objectives Check

Can you:

- **Name two** crosswind limits you must check before a crosswind take-off or landing?
- **Describe** how to calculate the crosswind component for a 20 kt wind at 45° to the runway?
- **Describe** how we correct drift on final — from the crab, through the flare, to touchdown on the upwind wheel?
- **Explain** why aligning earlier in the flare calls for more wing-low, and aligning later calls for less?
- **List three** control inputs applied during the landing roll in a significant crosswind?
- **Explain** why the aircraft tries to weathervane during the landing roll, and how we prevent it?
- ~~**Demonstrate**~~ **First experience of** taxiing, take-off, circuit and landing in a crosswind

---

# Arrival

<briefing-overview plane-position="4" controls></briefing-overview>

---

# Questions?

Any questions before the pre-flight brief?
