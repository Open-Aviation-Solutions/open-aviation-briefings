---
marp: true
theme: open-aviation-portrait
title: Crosswind Circuits — Pre-lesson Workbook
license: CC-BY-SA-4.0
pdf: true
draft: true
---

<!-- _class: lead -->

# Crosswind Circuits
## Pre-lesson Workbook

_CASA Recreational Pilot License (Aeroplane) — CASA Sample Syllabus Lesson 19, Pre-lesson Workbook_

Complete this before your lesson — on your own, at your own pace. For each topic: watch a video or read the pages given, then answer the questions in the space provided. Print this out, or write your answers in a notebook. It should take about 30–45 minutes in total, and you'll check it with your instructor at the start of the theory brief.

Until now you've mostly taken off and landed into wind. This lesson is about the days when the wind is across the runway. The limits, the windsock, the arithmetic and the control positions for taxiing can all be learnt at home, so that the lesson can spend its time on the take-off and landing technique.

All text in this workbook is licensed under [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [More info](https://openaviation.solutions/licensing)

<!--

All links were checked when this workbook was written (YouTube links via the oEmbed API, with lengths from the channels' own listings; the FAA handbooks and the CASA Visual Flight Rules Guide by reading the cited pages), but re-check them before printing for students, as they may have changed since. The videos have not been watched in full: watch them before choosing one for each topic.

The VFRG links are to version 8.3, where the PDF page is the printed page plus 12. If CASA publishes a new version, the page numbers will change.

Topic 1 asks the student for their aeroplane's maximum demonstrated crosswind and your school's crosswind limits. Have the POH (or a copy of the page) available to them, and know your school's limits before the lesson. If your aeroplane's POH gives no figure, the student has been told to ask you, so know what you'll tell them. The FAA's handbooks describe the POH figure as what was demonstrated in certification testing, while the CASA VFRG speaks of the aircraft's "crosswind limitation in the AFM" (p. 243): what the POH itself says is the answer to give, so check its wording. The VFRG page topic 2 assigns (p. 89) also calls it "the maximum crosswind limit of the aircraft", so be ready to explain the difference between a figure demonstrated in testing and a limitation, and what your POH makes it.

Topic 4 follows the FAA's control positions for a nosewheel aeroplane (AFH Figure 2-15). A tailwheel aeroplane holds the elevator differently into wind; if the student flies one, tell them.

-->

---

# 1. Crosswind limits

Before any crosswind take-off or landing, three limits matter: what your aeroplane has been shown to handle, what your school allows, and what you're ready for today. Your Pilot's Operating Handbook (POH) will usually give a **maximum demonstrated crosswind**: the strongest crosswind in which the type was shown to be controllable in flight testing before certification. The handbook below says it "is included on a placard in airplanes certificated after May 3, 1962" (p. 9-19); if your POH gives none, ask your instructor. Your school may set its own limits, and you set a **personal limit**, lowest of the three while you're learning.

**Watch (pick one):**
- [Explaining the rules - Avoiding runway excursions](https://www.youtube.com/watch?v=riWfM4xY2KY) — CASA (Australian), about 2 minutes.
- [HOW to find the CROSSWIND Limit...](https://www.youtube.com/watch?v=SB-i2LUqxGA) — FLY8MA.com Flight Training (US), about 6 minutes.

**Read:**
- FAA [Airplane Flying Handbook, Chapter 9](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/10_afh_ch9.pdf#page=18) — *Maximum Safe Crosswind Velocities* and *Common Errors*, pages 9-18 to 9-20.
- Your aeroplane's POH: find the maximum demonstrated crosswind.

**Answer:**

1. What is your aeroplane's maximum demonstrated crosswind? In which section of the POH did you find it, and does the POH call it a limitation? ________________________________

2. Under the certification standard the handbook describes, how strong a 90° crosswind must an aeroplane be shown to handle? Work it out for a stall speed in the landing configuration ($V_{SO}$) of 45 kt. ________________________________

3. The handbook's list of common errors in crosswind approaches and landings starts with one about this figure. What is it? ________________________________

4. Ask your instructor: what crosswind limits does your school set for you, dual and solo? ________________________________

5. Apply it: the crosswind on the only runway is within the POH figure but above your personal limit. Name two things you could do instead of taking off. ________________________________

<!-- TODO (instructor): pick one video above; delete the other. -->

---

# 2. Reading the windsock

On a day with a crosswind, the **windsock** shows you the wind at the runway itself, and it can change from one circuit to the next. It tells you which way the wind is blowing, roughly how strong it is, how much of it is across the runway, and whether it's gusting.

**Watch (pick one):**
- [Explaining the rules - Windsock interpretation](https://www.youtube.com/watch?v=yKDHDXv6Uis) — CASA (Australian), under 2 minutes.
- [How to read a windsock - GoFly Fix](https://www.youtube.com/watch?v=_qCJfOdYLME) — GoFly Online (Australian), about 6 minutes.

**Read:**
- CASA [Visual Flight Rules Guide](https://www.casa.gov.au/sites/default/files/2022-02/visual-flight-rules-guide.pdf#page=101) — *Wind speed and direction* and the *Windsock interpretation* figure, pages 89 and 90. Page 89 speaks of the aircraft's "maximum crosswind limit": compare it with what your POH calls its figure in topic 1.

**Answer:**

1. About how strong is the wind when the windsock is **horizontal**? When it's at 45° to the horizontal? ________________________________

2. The windsock is at 30° to the direction of the runway. About how much of the wind is crosswind? ________________________________

3. What does a windsock that swings rapidly in direction or angle tell you, and how should you treat it? ________________________________

4. The windsocks at each end of the runway point in different directions. Name two things that could cause it. ________________________________

5. Apply it: you're lined up on runway 36, facing north. The windsock's tail points to the south-west. Which direction is the wind **from**, and is the crosswind from your left or your right? ________________________________

---

# 3. The crosswind component

Only the part of the wind **across** the runway pushes you sideways: the **crosswind component**. The part along the runway is a **headwind** (or a **tailwind**) **component**. If $\theta$ is the angle between the wind and the runway:

$$\text{Crosswind} = \text{Wind speed} \times \sin\theta \qquad \text{Headwind} = \text{Wind speed} \times \cos\theta$$

In the cockpit, the **clock code** estimates it: read the angle in degrees as minutes on a clock. 15° is a quarter of the hour, so about a quarter of the wind is crosswind; 20° a third; 30° half; 45° three-quarters; 60° or more, all of it. (The exact values, $\sin\theta$, are 0.26, 0.34, 0.5, 0.71 and 0.87.) For the **headwind**, use the clock code on 90° minus the angle, since $\cos\theta = \sin(90^\circ - \theta)$: at 30° off the runway, read 60°, so all of it is headwind (exactly 0.87). If the angle is more than 90°, the wind is from behind, and the part along the runway is a **tailwind**. The crosswind is the clock code on 180° minus the angle, and the tailwind is the clock code on the angle minus 90°. For example, runway 35 with the wind from 100° at 12 kt is an angle of 110°: the crosswind is the clock code on 70°, so all of it, about 12 kt (exactly 11.3), and the tailwind is the clock code on 20°, so a third, about 4 kt (exactly 4.1).

**Watch (pick one):**
- [Ask Uncle Phil: The Crosswind Component when taking off or landing](https://www.youtube.com/watch?v=_t9G1ffBCwk) — Phil Unicomb Aviation, under 3 minutes.
- [Calculating Crosswinds & Headwinds: The Clock Code | EASA & UK Flight Training](https://www.youtube.com/watch?v=mfXz6oL0XME) — Clear Flight (UK), under 3 minutes.

**Read:**
- FAA [Pilot's Handbook of Aeronautical Knowledge, Chapter 11](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/phak/13_phak_ch11.pdf#page=25) — *Crosswind and Headwind Component Chart* and Sample Problem 10, pages 11-25 and 11-26.

**Answer:**

1. At 45°, is the clock code's estimate more or less than the exact crosswind? Why is that the safer way to be wrong? ________________________________

2. Apply it: runway 35, wind from 320° at 20 kt. What is the angle, the crosswind (clock code and exact), and the headwind? Is the crosswind from the left or the right? ________________________________

3. Apply it: the runway is 17/35, and the wind is from 100° at 12 kt. Work out the crosswind and the headwind or tailwind for each direction. Which runway do you use, and is the crosswind within your aeroplane's figure from topic 1? ________________________________

**Try it:** the [crosswind clock](https://open-aviation-solutions.github.io/open-aviation-components/crosswind-clock/) lets you set the wind and compare the clock code with the exact value.

<!-- TODO (instructor): pick one video above; delete the other. -->

---

# 4. Taxiing in a strong wind

The wind is already working on the aeroplane as you taxi. A wind from ahead tries to lift the upwind wing; a wind from behind can get under the tail and the wing and tip the aeroplane forward. So you hold the controls in the right position for the wind, all the way to the runway and back, and change them as you turn.

**Watch (pick one):**
- [ASI Safety Tip: Taxi Controls](https://www.youtube.com/watch?v=XTbAmHjd6hI) — Air Safety Institute (US), under 2 minutes.
- [Ep. 16: How to Taxi in a X-Wind | Cross wind taxi procedures](https://www.youtube.com/watch?v=Wh_FNE2Dg7I) — FLY8MA.com Flight Training (US), about 3 minutes.

**Read:**
- FAA [Airplane Flying Handbook, Chapter 2](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/airplane_handbook/03_afh_ch2.pdf#page=19) — pages 2-19 and 2-20, on taxiing in a quartering headwind and tailwind, with Figure 2-15.

**Answer:**

1. Quartering **headwind** from the left: which way do you turn the control wheel, and where do you hold the elevator? ________________________________

2. Quartering **tailwind** from the right: which way do you turn the control wheel, and where do you hold the elevator? ________________________________

3. Why is the elevator held **down** with the wind from behind? ________________________________

4. In a crosswind, which way does the aeroplane tend to turn as you taxi, and what do you steer with in your aeroplane? ________________________________

5. Apply it: the wind is from the north-east. You taxi north to the run-up bay, then turn round and taxi south. Where do you hold the control wheel and elevator on each leg? ________________________________

<!-- TODO (instructor): pick one video above; delete the other. -->

---

# Bring this to your lesson

- Bring your completed answers (printed, or your notebook)
- You'll check through them with your instructor at the start of the theory brief, and can ask about anything that didn't make sense
- From there, the live theory brief builds on this: the crosswind take-off, correcting drift on final, and the landing and landing roll

> Crosswind landings are a skill you build in the air. Knowing your limits, reading the windsock and working out the crosswind before you go leave your attention free for flying the aeroplane.
