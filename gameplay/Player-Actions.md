# **⏳ WORLD TIME SYSTEM — DESIGN OVERVIEW**

Time is a core mechanic. Everything the player does advances time, and time = **crystal stress**. This creates constant tension between exploration, survival, and responsibility to the crystal.

---

# **1. TOWNS — TIME COST FOR LOCAL ACTIONS**

Every building is a *node* in the town. Moving between nodes costs time (small but accumulative).

### **Examples**

| Action                       | Time Cost                          |
| ---------------------------- | ---------------------------------- |
| Move from town gate → market | 5 minutes                          |
| Enter store                  | 2 minutes                          |
| Buy/sell items               | 3–10 minutes depending on quantity |
| Visit Temple of Solara       | 10 minutes                         |
| Participate in prayer ritual | 20 minutes                         |
| Go to training grounds       | 10 minutes                         |
| Train (spar, drills, study)  | 30–180 minutes                     |
| Talk to NPCs for information | 5–20 minutes depending on depth    |
| Craft items at workshop      | 30–60 minutes                      |
| Cook food at home/inn        | 10–40 minutes                      |
| Sleep (progress to next day) | 8 hours                            |

**Why this works:**
The player *feels* that every small decision pushes the world closer to crisis, encouraging meaningful planning.

---

# **2. WORLD MAP — TIME COST FOR TRAVEL**

Movement between major locations on the overworld is node-to-node like **Fire Emblem Echoes** or **Octopath Traveler**, but each movement consumes time.

### **Examples**

| Route                                    | Time Cost                              |
| ---------------------------------------- | -------------------------------------- |
| Capital → Outer Farmlands                | 30 minutes                             |
| Farmlands → Riverlands                   | 40 minutes                             |
| Riverlands → Forest of Light             | 1 hour 20 minutes                      |
| Capital → Border of Desert Island (ship) | 12 hours                               |
| Desert crossing node → node              | 2–6 hours depending on weather effects |

**Modifiers**

* **Mounts** reduce travel time by 20–50%.
* **Weather** may add time (sandstorms slow desert travel).
* **Night travel** is faster for Noctari later in the game (but not Solari).

---

# **3. FIELD AREAS — ACTIONS THAT CONSUME TIME**

When the player arrives at a field location (Forest, River, Plains, Overgrowth Zone, etc.), they can perform contextual actions.

Each action → time + chance of encounter.

### **Examples**

**Forest of Light**

* Forage for herbs → 20 minutes (20% encounter)
* Search for rare creatures → 45 minutes (50% encounter)
* Meditate under a glowing tree → 30 minutes (lowers stress but small)
* Train weapon skills → 60 minutes (no encounter)
* Hunt monsters → 40 minutes (guaranteed encounter)

**Riverlands**

* Fish → 15 minutes per attempt (25% encounter)
* Collect minerals from riverbank → 20 minutes
* Scout upstream → 30 minutes (15% encounter)
* Gather water (crafting) → 5 minutes

**Overgrowth Zone (near Solara Crystal)**

* Extremely high encounter chance
* Forage → 20 minutes (80% encounter)
* Explore ruins → 40 minutes (100% encounter)
* Collect crystal residue → 60 minutes (mini-event)
* Retreat to safe point → 10 minutes

---

# **4. MONSTER ENCOUNTERS — TIME IMPACT**

Combat also consumes time in-world.

| Combat Type              | Time Cost     |
| ------------------------ | ------------- |
| Small skirmish           | 10–20 minutes |
| Strong monster encounter | 30–60 minutes |
| Boss fight               | 1–3 hours     |

This adds tension—farming XP is not free.

---

# **5. CRAFTING, COOKING, STUDYING — TIME COSTS**

These are “downtime actions” similar to **Persona’s time system** but on a more granular scale.

### **Examples**

| Action                  | Time Cost  |
| ----------------------- | ---------- |
| Craft basic item        | 10–20 mins |
| Craft weapon            | 1–3 hours  |
| Cook meal               | 15–40 mins |
| Study Solari scriptures | 30 mins    |
| Practice martial skills | 1 hour     |
| Repair gear             | 30 minutes |

---

# **6. PLAYER DECISIONS AFFECT CRYSTAL STRESS**

The Solara Crystal accumulates stress:

* **passively over time**
* **faster if monsters roam freely**
* **faster if the player delays subjugations**

Each “day” increases stress by X.
Each monster threat level adds stress modifiers.

Player actions may reduce or slow stress:

* Destroying monster nests → lowers stress growth temporarily.
* Completing Solari rituals → slows stress accumulation.
* Heroic victories → small reductions.
* Recruiting help from hybrid races → slows acceleration but doesn’t reduce current stress.

---

# **7. WHY THIS SYSTEM WORKS**

### **Narrative integration**

Every choice moves the world forward and pushes the protagonist closer to the truth about the religion.

### **Mechanical tension**

Should you:

* explore for better gear?
* train for the next subjugation?
* help reduce stress?
* or ignore duties and risk catastrophe?

### **Replay value**

Players can approach time differently and experience different consequences.

---

# 🌞 **TEREA CALENDAR SYSTEM**

### **Structure**

* **1 year = 12 months**
* **1 month = 30 days**
* **1 week = 6 days**
* **Day Cycle:** Dawn → Morning → Midday → Dusk → Night → Deep Night
* **Seasons:**

  * **Radiant Season** (High light attunement, Solari strongest)
  * **Balance Season** (Neutral conditions)
  * **Shadow Season** (Monster activity increases)
  * **Flux Season** (Crystals fluctuate; hybrid races behave differently)

### **Calendar Mechanics**

* Certain actions may vary in cost/time depending on season.
* Some classes gain or lose effectiveness depending on time of day.
* Each year the **Solara Crystal accumulates stress**, bringing the cycle closer to the 500-year implosion.

---

# 🕒 **TIME-BASED EVENTS**

These events happen automatically as the player progresses through the calendar.

### **1. Festivals (Peace-Time Events)**

Happen in towns. Increase morale, quests, rewards.
Examples:

* **Day of Radiance (early Radiant Season)**
  Blessings give temporary buffs, restore hero cooldowns faster.

* **Founding Reverence (mid-Balance)**
  Lore-heavy event reinforcing Solari propaganda about “hero sacrifices.”

* **Lightfall Vigil (late Shadow)**
  NPCs grow anxious; monsters get stronger at night.

---

### **2. Monster Waves (Danger Events)**

Triggered by:

* New moons
* End of Shadow Season
* Crystal stress reaching tier thresholds

Types:

* **Wild Surge:** monsters flood the desert island
* **Crystal Pulse Mutation:** monsters near the Solara Crystal gain new traits
* **Rift Opening:** rarer, spawns elite monsters and minibosses

Consequences:

* Town defenses require repair (costs time!)
* Temporary new dungeons open
* NPC casualties can occur if ignored

---

### **3. Political Changes (Story Events)**

These shift the world and open new questlines.

Examples:

* **The Bishop’s Mandate Renewal (annually):**
  New rules change which quests appear (e.g., more “forced volunteer inspection missions”).

* **Heroic Census (every 2 years):**
  Raised tension around selection of “volunteers.”
  Protagonist may see evidence of inconsistencies.

* **Council Disputes:**
  Factions argue about how soon to “maintain” the crystal.
  A council victory affects available missions.

* **Capital Lockdown:**
  Triggered by monster wave or political scandal.
  Player cannot enter/exit for specific time.

---

# 🔥 **TIME-BASED HERO SKILL COOLDOWNS**

Instead of typical turn-based cooldowns, yours recharge using **world time**, not battle turns.

### Examples:

### **Radiance Burst**

* Cooldown: **4 hours of game time**
* Faster recharge during **day**, slower during **night**

### **Solar Guard Mode**

* Cooldown: **12 hours**
* Only recharges while **resting** or being inside an illuminated area.

### **Purifying Cleave**

* Cooldown resets **at dawn only**, encouraging time planning.

### **Hero’s Oath (Ultimate)**

* Cooldown: **1 month**
* Can only be used during New Dawn Festivals for full effect.

This makes long-term planning essential:

* Do you use your ultimate before traveling into the desert?
* Or wait for a festival that is 6 days away?

---

# 🌍 **ZONES THAT TRANSFORM WITH TIME**

Zones evolve naturally as time passes, making the world feel alive and strategic.

---

## **1. Great Desert Island (Umbrakine territory)**

* **During Shadow Season:**

  * Sandstorms occur more frequently
  * New caves open, others collapse
  * Umbrakine NPCs behave differently or hide
* **During Radiant Season:**

  * Solar oases appear (temporary buffs/resources)
  * Monster spawns decrease
* **Year 300–500 range (crystal higher stress):**

  * Dark fissures open
  * Stronger “stress monsters” wander the dunes

---

## **2. Solari Northwest Island**

* **Crystal Stress Levels:**
  0–20%: normal flora, stable monster activity
  20–40%: overgrowth increases, radiant beasts appear
  40–60%: capital faces monster incursions
  60–80%: forests become corrupted, new monster species spawn
  80–100%: the land becomes unrecognizable; survival gameplay intensifies

* **Seasons:**

  * Radiant Season: Light flora blooms; rare ingredients
  * Shadow Season: forests darken; corrupted beasts roam

---

## **3. Noctari Southeast Island (later arcs)**

* **Night Cycles:**

  * Extended nights → enhanced Noctari abilities
  * New lunar-powered materials appear
* **Solar eclipses:**

  * Entire zones shift layout
  * Monsters behave erratically
  * Special dungeons open only during eclipse windows

---

# 🧭 HOW THIS INTERLOCKS WITH YOUR MECHANICS

### **Movement Costs Time**

So time affects:

* Monster difficulty
* Crystal stress accumulation
* Skill cooldowns
* NPC schedules
* Festivals or political events appearing or disappearing

### **Actions Take Time**

So every choice progresses world events:

* Crafting → political event triggers
* Cooking → festival begins
* Foraging → dark fissure emerges
* Fishing → skill’s real-time cooldown ends
* Talking to NPCs → new month starts

### **Exploration Feels Risky and Alive**

Entering a zone at the wrong time can be catastrophic:

* Traveling through desert during a sandstorm season is deadly
* Approaching Solara Crystal near implosion is suicide

---

# ✅ **Updated Time System (Harmonized With Lifespans & Crystal Cycle)**

## **1. Core Principle: Time Must Feel Significant Across Races**

Because the races have *very different lifespans*, time must scale so that:

* **Solari (150–180 yrs)** → feel constant urgency
* **Umbrakine (180–250 yrs)** → moderate pressure
* **Noctari (350–400 yrs)** → long-term planners
* **Crystal (500 yrs)** → long generational arc, but still threatened

### **Chosen Conversion Scale**

To make both story and gameplay work:

### **🎮 1 day = 1 turn of world time**

**🎮 1 year = 360 days (12 months × 30 days)**
This keeps calculation straightforward.

### **Character Age Progression**

To ensure players *see aging* but don’t become old too quickly:

* **1 real-life hour of gameplay = ~1–2 in-game years** (depending on player action density)
* **A single full playthrough = ~10–30 in-game years**

This allows:

* Solari to age from teen → adult → aging visibly
* Umbrakine to age slowly
* Noctari to appear almost timeless
* The crystal to accumulate meaningful stress without imploding instantly

---

# ✅ **2. Updated Time Costs for Actions (Adjusted by Race Longevity)**

### **A. Town Actions**

Solari live short lives → town life should feel busy, efficient.
Noctari are long-lived → more leisure by nature.
Umbrakine → in-between.

But for gameplay fairness, **the player’s chosen race modifies time cost**:

### **Base Town Action Costs**

| Town Action  | Base Time | Solari Adjust | Noctari Adjust | Umbrakine Adjust |
| ------------ | --------- | ------------- | -------------- | ---------------- |
| Visit shop   | 30 min    | 20 min        | 40 min         | 30 min           |
| Visit shrine | 1 hour    | 40 min        | 1.5 hours      | 1 hour           |
| Talk to NPC  | 10 min    | 8 min         | 15 min         | 10 min           |
| Crafting     | 2 hours   | 1.5 hours     | 3 hours        | 2 hours          |
| Cooking      | 30 min    | 20 min        | 45 min         | 30 min           |

**Why?**
Solari are fast and urgent → rush activities.
Noctari take their time → slow, deliberate.
Umbrakine are balanced.

---

### **B. Overworld Travel**

Because the world is huge, travel time governs pacing.

| Travel Type              | Base Time                        |
| ------------------------ | -------------------------------- |
| Plains tile              | 2 hours                          |
| Forest tile              | 3 hours                          |
| Mountain tile            | 6 hours                          |
| Desert tile              | 4 hours                          |
| Crossing island via port | 12–24 hours depending on weather |

**Race modifies stamina:**

* **Solari** → 0.8× travel time (fast but fragile)
* **Umbrakine** → 1.0× travel time
* **Noctari** → 1.2× travel time (slow but safe)

---

### **C. Wilderness Actions**

| Action           | Time Cost          |
| ---------------- | ------------------ |
| Foraging         | 1–2 hours          |
| Fishing          | 1 hour per attempt |
| Searching ruins  | 3 hours            |
| Monster scouting | 1 hour             |

Each action has a **monster encounter probability** tied to time.

---

# ✅ **3. Calendar & Seasonal Integration**

### **Calendar**

* 12 months
* 4 seasons
* 30 days per month

### **Crystal Stress Scaling**

Because crystals implode every **500 years**, time should matter.

### **Every in-game week → +0.1% crystal stress**

If no intervention occurs:

* 1 year = 5% stress
* 100 years = 500% stress (implosion)

Players must **slow or mitigate**, not prevent, the implosion.

Hybrid help reduces **rate**, not **stress**.

---

# ✅ **4. Time-Based World Transformations**

### **Zone Changes Over Years**

* Forests shift boundaries each decade
* Desert expands slowly as stress rises
* Coastal towns sink or grow due to tides
* Ruins unlock only in certain years
* Monster mutation cycles every 8–12 years
* Overgrowth intensifies in the Crystal Zone the closer it gets to implosion

---

# ✅ **5. Skill Cooldowns (In-world Time)**

Unique JRPG mechanic: skills consume **time**, not just MP.

### Examples:

| Skill           | Cooldown | Explanation                           |
| --------------- | -------- | ------------------------------------- |
| Solar Slash     | 2 hours  | Requires sun alignment                |
| Radiant Barrier | 12 hours | Needs entire rotation of light energy |
| Ancestral Guard | 2 days   | Requires ritual recovery              |
| Purge Wave      | 1 week   | Hero must realign aura                |

This reinforces the “time is a resource” theme.

---

# ✅ **6. Narrative Harmony With Lifespans**

### **Why time matters differently by race**

* Solari: **Life is short** → urgency, heroism, fear of wasted time
* Umbrakine: **Steady lives** → more cautious, slow buildup
* Noctari: **Long-lived** → think in decades, not days

This influences:

* Dialogue styles
* Quest deadlines
* Cultural expectations
* Political systems
* Religion and rituals

---

## Solari — Player-Facing Rules & Design Notes

Solari are the short-lived, light-attuned caretakers of the Solara Crystal. Design their player-facing systems to emphasize urgency, ritual efficiency, and meaningful trade-offs between time and lifespan.

- Role: urgent, decisive playstyle; excels at light rituals and root maintenance but pays larger personal cost when performing life-force stabilizations.
- Time Modifiers (summary): Solari perform many town actions faster (see town action table) and travel at ~0.8× base time. These modifiers are intentionally small but noticeable to reward speed-focused play.

- Rituals & Maintenance:
  - Solari rituals are more effective at reducing local stress growth than other races (example: a standard Solari ritual might reduce local stress growth rate by 5–10% for several days), but each ritual incurs a lifespan cost (example: 1–3 years per medium ritual). Designers can tune the exact numbers to balance narrative weight versus player agency.
  - Emergency Stabilization (design pattern): a short, high-cost option (e.g., "Root Overbind") that instantly stabilizes a node (1 hour in-world) but consumes multiple years of the character's lifespan. Use this for dramatic player choices.

- Combat & Cooldowns:
  - Solari cooldowns tend to recharge faster during daylight and in illuminated zones. Reward light-oriented positioning and time-of-day planning.
  - Example: Radiance Burst (4-hour cooldown) recharges 20–50% faster in daytime or near active root nodes.

- Narrative & Quest Design:
  - Use short deadlines and visible ageing cues to make Solari decisions feel consequential (e.g., festival deadlines, urgent maintenance missions that require trade-offs).
  - Create moral choices that emphasize sacrifice vs. pragmatic delay: perform a ritual now (lose years, slow stress) or delay to gather resources (risk mutation/implosion acceleration).

- Designer tips:
  - Keep Solari options readable: display estimated lifespan cost for each ritual action so players can weigh decisions.
  - Introduce tools/traits that can reduce ritual cost (rare items, Umbrakine-assisted rites) to provide strategic depth.
