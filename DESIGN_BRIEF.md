# Gnaw & Order — Design Brief

**Status:** Locked from player decisions (speech notes cleaned into requirements)  
**Genre:** Colony / vault-style management sim  
**Inspiration:** Fallout Shelter, re-themed around beavers  
**Working title:** Gnaw & Order

---

## 1. Pitch

You are the overseer of a growing beaver colony. Start with a simple dam mound over a river, bring in new members, keep them fed and satisfied, send workers out for sticks and quality lumber, and expand the lodge downward as facilities grow. Early game is building, population, and soft politics — not combat or disaster micromanagement.

---

## 2. Core fantasy

**Locked:** Colony overseer.

Player loop (spoken intent, first slice):
1. Build the dam / lodge.
2. Attract or gain colony members.
3. Defend lightly from foxes (threat presence later; not a combat systems focus yet).
4. Past a membership threshold, manage satisfaction / happiness.
5. Send beavers out to collect **sticks** and **quality lumber**.
6. Soft politics / influence as the colony grows.
7. Dam upkeep and population management.

---

## 3. Camera & presentation

**Locked:** Vault-style cross-section.

### How it should feel
- **Cutaway lodge** that **scrolls downward** as you expand.
- **At the start:** mostly a big **mound / dam** silhouette — only ~2–3 spaces (your dens + early facilities), with entrances and an exit.
- **As facilities are added:** the view scrolls down into dirt / earth layers; more rooms appear below.
- **Top of screen:** mound crest + **skybox**, trees stretching left/right.
- **River framing:** mound sits **over a river**; water visible on both sides.
- **Weather effects** on the surface (visual set dressing for now).

---

## 4. Art style

**Locked:** High-detail realistic pixel art, **sprite-based**.

- Not chibi / ultra-cartoon.
- Readable high-quality pixel sprites with careful material detail (fur, wood, water).

---

## 5. Tech & platforms

### Engine (must)
**Godot**, compilable and runnable on the **Linux** box where workers / agents develop. Demos also need to run on **macOS** (MacBook).

This is a **hard requirement:** Linux build + Mac demo path.

### Platform priority (from decisions)
- Development home: **Linux**
- Demo target called out: **macOS**
- Windows / web: not required for the first slice

---

## 6. Resources & economy

### Central puzzle
Water is **part of a resource triangle**, not a flood/drought crisis simulator. Water is **set dressing + a resource**, not a primary disaster system.

### v1 resources
| Resource | Notes |
|---|---|
| **Water** | Needed / provided; under the resource umbrella, not flood minigame |
| **Sticks** | Common wood / basic builds |
| **Quality lumber** | Higher-tier building stock |
| **Food** | Colony sustenance |
| **Building materials** | General construction needs (may overlap with sticks/lumber — refine in impl) |
| **Morale / happiness** | Soft resource; politics & usurpation hook |

### Later (not v1)
Equipment, spears, popularity, influence meters as explicit systems.

### Seasonal note (open)
Winter behavior for beavers is uncertain; **for now treat the world as autumn**, forget full season cycle. May return later.

---

## 7. Threats & systems — cut / defer

| Idea from original handoff | Decision |
|---|---|
| Floods & droughts | **Cut** — water is dressing + resource only |
| Predators | **Like the idea**, but **no direct confrontation** until core loop exists; later: spears, armor, bark weapons |
| Rival colonies / territorial raids | **Defer** — later via politics / influence |
| Structural failure as deep sim | **Too much for now** — keep dam “maintained if enough idle beavers” |
| Disease / parasites | **Cut** |
| Full seasons | **Cut for now** — autumn only; revisit later |
| Humans | **Cut** |

### Outings
Send beavers on resource runs; they consume time / remove from the stash flow — **no physical expedition map combat** in v1.

---

## 8. Win & lose (prototype)

### Win
Survive **one whole month** spanning **autumn → winter** (prototype endurance goal).

### Lose
- Population collapses (colony empties / fails).
- Dam collapses (keep as a fail state if integrity is neglected — not a deep sim).
- Critical water / food shortages cause **civilians / beavers to leave**.
- Happiness critically low → **usurpation**: another beaver takes your place / blessing and **the game ends**.

---

## 9. Roles & labor

| Role | Decision |
|---|---|
| **Foragers** | **Yes** — gather food |
| **Builders** | Not a hard class — **any available beaver** from general population can build |
| **Dam engineers** | Same — if a couple of beavers are free, dam stays maintained |
| **Guards** | **No dedicated guards** — every beaver in the dam contributes to defense when threats arrive |
| **Breeders / nursery** | **Yes** |
| **Healers** | **No** — beavers die or they don’t; no healing loop |
| **Researchers / tech tree** | **Defer** — no tech tree in the first slice |

---

## 10. Setting / lore

**Locked:** Pure wildlife sim — no humans.

---

## 11. Prototype goals

| Decision | Lock |
|---|---|
| First-hour priority | **Build + assign loop** |
| Scope | **Tiny vertical slice** |

### Vertical slice should prove
1. Mound + short cutaway lodge with 2–3 starting spaces, river/sky framing.
2. Assign / free-labor build + forage.
3. Resource triangle: water, sticks, quality lumber (+ food, happiness).
4. Population growth via nursery / members.
5. Happiness pressure past a membership threshold.
6. One-month autumn→winter survival win; leave / usurpation lose paths sketched.

### Explicitly out of slice
Combat systems, floods/droughts, disease, rival raids, humans, tech tree, deep structural sim, full season suite.

---

## 12. Open questions (resolve later)

1. Exact month length / time scale (real-time vs compressed days).
2. How fox “defense” appears before combat systems exist (ambient threat? scripted scare? deferred entirely until post-basics?).
3. Whether “building materials” is distinct from sticks / quality lumber or a UI umbrella.
4. Dam-collapse fail: numerical integrity meter vs narrative threshold.
5. Usurpation: instant game-over cutscene vs short contested sequence.

---

## 13. Source notes

Player decisions captured from the decision board + speech-to-text dump. Original exploratory handoff kept for history; **this brief overrides** the handoff wherever they conflict (especially water-as-disaster, seasons, roles, threats, and win/lose).
