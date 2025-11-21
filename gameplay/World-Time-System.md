Below is a polished, complete system for your time-based world-movement mechanics that ties directly into the Solara Crystal’s stress accumulation and the pacing of your JRPG.

---

# World Time System — Design Overview

Time is a core mechanic. Everything the player does advances time, and time = **crystal stress**. This creates constant tension between exploration, survival, and responsibility to the crystal.

---

# 1. Towns — Time Cost for Local Actions

Every building is a *node* in the town. Moving between nodes costs time (small but accumulative).

### Examples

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

# 2. World Map — Time Cost for Travel

Movement between major locations on the overworld is node-to-node like **Fire Emblem Echoes** or **Octopath Traveler**, but each movement consumes time.

### Examples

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

# 3. Field Areas — Actions That Consume Time

When the player arrives at a field location (Forest, River, Plains, Overgrowth Zone, etc.), they can perform contextual actions.

Each action → time + chance of encounter.

### Examples

#### Forest of Light

* Forage for herbs → 20 minutes (20% encounter)
* Search for rare creatures → 45 minutes (50% encounter)
* Meditate under a glowing tree → 30 minutes (lowers stress but small)
* Train weapon skills → 60 minutes (no encounter)
* Hunt monsters → 40 minutes (guaranteed encounter)

#### Riverlands

* Fish → 15 minutes per attempt (25% encounter)
* Collect minerals from riverbank → 20 minutes
* Scout upstream → 30 minutes (15% encounter)
* Gather water (crafting) → 5 minutes

#### Overgrowth Zone (near Solara Crystal)

* Extremely high encounter chance
* Forage → 20 minutes (80% encounter)
* Explore ruins → 40 minutes (100% encounter)
* Collect crystal residue → 60 minutes (mini-event)
* Retreat to safe point → 10 minutes

---

# 4. Monster Encounters — Time Impact

Combat also consumes time in-world.

| Combat Type              | Time Cost     |
| ------------------------ | ------------- |
| Small skirmish           | 10–20 minutes |
| Strong monster encounter | 30–60 minutes |
| Boss fight               | 1–3 hours     |

This adds tension—farming XP is not free.

---

# 5. Crafting, Cooking, Studying — Time Costs

These are “downtime actions” similar to **Persona’s time system** but on a more granular scale.

### Examples

| Action                  | Time Cost  |
| ----------------------- | ---------- |
| Craft basic item        | 10–20 mins |
| Craft weapon            | 1–3 hours  |
| Cook meal               | 15–40 mins |
| Study Solari scriptures | 30 mins    |
| Practice martial skills | 1 hour     |
| Repair gear             | 30 minutes |

---

# 6. Player Decisions Affect Crystal Stress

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

# 7. Why This System Works

### Narrative Integration

Every choice moves the world forward and pushes the protagonist closer to the truth about the religion.

### Mechanical Tension

Should you:

* explore for better gear?
* train for the next subjugation?
* help reduce stress?
* or ignore duties and risk catastrophe?

### Replay Value

Players can approach time differently and experience different consequences.

---

# Terea Calendar System

### Structure

* **1 year = 12 months**
* **1 month = 30 days**
* **1 week = 6 days**
* **Day Cycle:** Dawn → Morning → Midday → Dusk → Night → Deep Night
* **Seasons:**

  * **Radiant Season** (High light attunement, Solari strongest)
  * **Balance Season** (Neutral conditions)
  * **Shadow Season** (Monster activity increases)
  * **Flux Season** (Crystals fluctuate; hybrid races behave differently)

### Calendar Mechanics

* Certain actions may vary in cost/time depending on season.
* Some classes gain or lose effectiveness depending on time of day.
* Each year the **Solara Crystal accumulates stress**, bringing the cycle closer to the 500-year implosion.

---

# Time-Based Events

These events happen automatically as the player progresses through the calendar.

### 1. Festivals (Peace-Time Events)

Happen in towns. Increase morale, quests, rewards.
Examples:

* **Day of Radiance (early Radiant Season)**
  Blessings give temporary buffs, restore hero cooldowns faster.

* **Founding Reverence (mid-Balance)**
  Lore-heavy event reinforcing Solari propaganda about “hero sacrifices.”

* **Lightfall Vigil (late Shadow)**
  NPCs grow anxious; monsters get stronger at night.

---

# 2. Monster Waves (Danger Events)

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

# 3. Political Changes (Story Events)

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

# Time-Based Hero Skill Cooldowns

Instead of typical turn-based cooldowns, yours recharge using **world time**, not battle turns.

### Examples

#### Radiance Burst

* Cooldown: **4 hours of game time**
* Faster recharge during **day**, slower during **night**

#### Solar Guard Mode

* Cooldown: **12 hours**
* Only recharges while **resting** or being inside an illuminated area.

#### Purifying Cleave

* Cooldown resets **at dawn only**, encouraging time planning.

#### Hero’s Oath (Ultimate)

* Cooldown: **1 month**
* Can only be used during New Dawn Festivals for full effect.

This makes long-term planning essential:

* Do you use your ultimate before traveling into the desert?
* Or wait for a festival that is 6 days away?

---

# Zones That Transform with Time

Zones evolve naturally as time passes, making the world feel alive and strategic.

### 1. Great Desert Island (Umbrakine territory)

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

### 2. Solari Northwest Island

* **Crystal Stress Levels:**
  0–20%: normal flora, stable monster activity
  20–40%: overgrowth increases, radiant beasts appear
  40–60%: capital faces monster incursions
  60–80%: forests become corrupted, new monster species spawn
  80–100%: the land becomes unrecognizable; survival gameplay intensifies

* **Seasons:**

  * Radiant Season: Light flora blooms; rare ingredients
  * Shadow Season: forests darken; corrupted beasts roam

### 3. Noctari Southeast Island (later arcs)

* **Night Cycles:**

  * Extended nights → enhanced Noctari abilities
  * New lunar-powered materials appear
* **Solar eclipses:**

  * Entire zones shift layout
  * Monsters behave erratically
  * Special dungeons open only during eclipse windows

---

# How This Interlocks with Your Mechanics

### Movement Costs Time

So time affects:

* Monster difficulty
* Crystal stress accumulation
* Skill cooldowns
* NPC schedules
* Festivals or political events appearing or disappearing

### Actions Take Time

So every choice progresses world events:

* Crafting → political event triggers
* Cooking → festival begins
* Foraging → dark fissure emerges
* Fishing → skill’s real-time cooldown ends
* Talking to NPCs → new month starts

### Exploration Feels Risky and Alive

Entering a zone at the wrong time can be catastrophic:

* Traveling through desert during a sandstorm season is deadly
* Approaching Solara Crystal near implosion is suicide

---
