# Game UI

> **Topic** — Game UI fundamentals, design principles, and the HUD
> **Core idea** — The same information becomes a different interface depending on where and how it is drawn

---

## Contents

1. Fundamentals
2. Design principles and practice
3. The HUD
4. Takeaways

---

## 1. Fundamentals

### UI and UX

UI is the visual surface through which a player reads and manipulates game information — health
bars, buttons, icons, menus. UX is the whole of what the player experiences: immersion, learning
curve, satisfaction. UI is one component of UX, not a synonym for it.

In practice the roles split and then meet. A UX designer maps where information lives and how the
player reaches it; a UI designer builds that journey out of visual elements. The two work closely
and are often merged into one role.

### What game UI is for

- **Convey information** — current state: health, resources, objectives
- **Support input** — what actions are available and what an input did
- **Give feedback** — success, failure, damage, immediately
- **Preserve immersion** — stay out of the way and belong to the world

### Menu and system screens

**Title, main menu, settings** — top-level screens reachable regardless of play state.
**Pause, inventory, skill tree, map** — the management screens a player returns to repeatedly.
**Tutorial and FTUE** — not a menu but a separate flow that teaches controls and goals on first play.
**Shop, trade, social, mailbox** — long-term retention and personalization.

### The four categories of UI

> Fagerholt & Lorentzon, *"Beyond the HUD — User Interfaces for Increased Player Immersion in FPS
> Games"*, Chalmers University of Technology, 2009

| Category | Definition | Example |
|---|---|---|
| **Diegetic** | Exists in the game world; characters can perceive it | Dead Space's RIG suit health, a sniper scope view |
| **Meta** | Not in the world, but represents character state across the screen | Red flash on damage, desaturation at low health |
| **Spatial** | Placed in 3D space but invisible to characters | Teammate markers, 3D directional arrows |
| **Non-diegetic** | Separated from the world — the traditional HUD | Health bar, ammo counter, main menu |

**The categories describe implementation, not information.** The same fact — health — can land in
any of the four depending on where it is drawn. A Street Fighter health bar overlaid on screen is
non-diegetic; the same value rendered on Dead Space's suit is diegetic.

The HUD is **an orthogonal axis**, not a fifth category. A typical HUD is non-diegetic, but Dead
Space builds an entirely diegetic one by painting health and ammo onto the suit and weapon.

---

## 2. Design principles and practice

### Principles

**Make the complex simple.** The point of visual design is to render complicated information so a
player can understand and act on it immediately.

**Know the audience.** You can only design an intuitive path once you know who is walking it and how
they think.

**Treat it as one ecosystem.** A UI designer owns the whole visual experience from menus to HUD and
has to bind it into a single coherent flow.

**Enforce consistency.** Once rules exist for color, type, and screen position, one decision
propagates to everything else and holds the whole together.

### Case study — theme-driven design

Riot Games' League of Legends client redesign unified typography, iconography, color, and layout
under a single theme: **Hextech magic**.

| Decision | What it did |
|---|---|
| Define one core theme | Doors, equipment, effects — every visual choice traced back to Hextech |
| Treat layout as a puzzle | Re-cut proximity between elements so related information reads as one group |
| Unify iconography | Every icon on the same grid and tone, so the set reads as one language |
| Systematize color | Distinct roles for teams, states, and currencies under one color vocabulary |

### Five principles of UI motion

- **Responsiveness** — interaction feels immediate; clicks land smoothly
- **Intention** — motion pulls the eye toward the key action or path
- **Awareness** — elements react to their position and context on screen
- **Consistency** — the same type of action reuses the same motion pattern
- **Physical intuition** — friction and scale make movement feel like it obeys real forces

### Platform considerations

| Platform | Input | Safe area and layout | Notes |
|---|---|---|---|
| PC | Mouse and keyboard | Wide resolution range → fluid layout | Higher information density, multiple tooltips and windows |
| Console | Gamepad | TV safe zone — title safe 80–90%, action safe 90–93% (varies by standard and manufacturer) | Cursorless D-pad/stick navigation; larger type and icons required |
| Mobile | Touch | Notch and home indicator safe areas | Minimum touch target 44×44pt (iOS HIG) / 48×48dp (Material); account for the thumb zone |

**Information density is a genre question.** Trading card games, 4X, and simulation push large
amounts of information in real time and need dense, extensive UI. Narrative-led games need far less
and can stay minimal. The same game shifts across platforms — Fortnite arranges information
differently on PC than on mobile.

### Workflow

Three roles complete one interface. The UX designer draws the information flow; the UI designer
stacks visual elements on top of it; the motion graphics artist works across the whole process,
reinforcing what the interface communicates and guiding interaction.

---

## 3. The HUD

### Origin

HUD — head-up display — comes from fighter cockpits, where it let a pilot read speed, altitude, and
attitude without lowering their head to the instrument panel. It saw practical use in 1970s military
aircraft such as the A-7D and Saab 37 Viggen before spreading to cars and games.

In games, a HUD is an information overlay **fixed to screen coordinates**, holding its position
regardless of what the camera or character does.

### Core components

| Element | Role |
|---|---|
| Health / lives | Survival state |
| Time | Countdowns, lap times, survival duration |
| Weapon / ammo | Current loadout and available resources |
| Score / progress | Points, currency, level, experience, quest state |
| Minimap | Terrain, allies, enemies, objectives — sometimes with fog of war |
| Compass / quest marker | Direction to the objective |
| Crosshair | Aim point and hit confirmation |
| Stealth gauge | How exposed the player currently is |
| Social — nameplates, chat | Player identity and conversation in online games |

### HUD by genre

| Genre | Characteristic treatment |
|---|---|
| RTS | Context panel plus a fog-of-war minimap |
| Fighting | Health bars top-left and top-right, draining inward on each hit |
| FPS / TPS | Crosshair (HUD) plus a red screen flash on damage (meta) |
| Racing | Lap time, position, speedometer, and a minimap compressed along the route |
| Online / MMORPG | Persistent nameplates and chat, with party health kept separate |

### Design principles

**Don't cover the action.** Keep the HUD off the space where play happens — SuperTux leaves most of
the screen clear and confines information to a single corner.

**Optimize eye travel.** Fast action reads better near the center; strategy tolerates corners.
Warzone 2100 concentrates its panels in the corner and along the bottom.

**Unify the visual system.** Elements cannot each have their own style. OpenTTD holds graphs,
construction, and vehicle windows to one tone.

**Appear and disappear with context.** Rather than showing everything always, surface elements only
when needed — Wesnoth reveals a unit's name and movement panel only on selection or hover.

### Four ways to show health

| Method | Character |
|---|---|
| Number (0–100%) | Exact but slower to read at a glance |
| Bar | Drains inward on each hit — the fighting game standard (Tekken, Street Fighter) |
| Hearts | Discrete units lost one at a time — *The Legend of Zelda* |
| Contextual icon | Invisible until hit, deepening as damage accumulates and fading on recovery — the "Crimson Omen" at the center of the screen in *Gears of War* |

### Four ways to implement a gauge

**Geometry** — draw a fan mesh up to the fill ratio, or cut the filled region with a prepared alpha
mask. Cheap, but the texture can distort depending on how it is cut.

**Engine fill** — the standardized version of UV cutting. Unity exposes `Image.fillAmount` (0–1),
UMG uses `ProgressBar` Percent, Godot's `TextureProgressBar` combines value/max_value with fill_mode
to control direction.

**Shader** — decide fill per pixel. Radial gauges commonly derive an angle with `atan2` and compare
it against the fill ratio; a cheaper gradient-texture variant exists but is limited to 256 steps at
8-bit and resists antialiasing at the boundary.

**Frames and states** — precompute sprites or an animation per fill ratio and simply pick a frame
index. Common in pixel art and Scaleform-style pipelines, where the artist leads.

**Choosing an implementation is a pipeline question as much as a technical one.** Even a simple
gauge or timer carries different trade-offs depending on how it is filled. In practice such GUI is
often built in Flash/Scaleform rather than shaders — the health bar is authored as an animation and
the value only selects which frame to show, so an artist can iterate in familiar tools without
programmer support.

### Trends — customization and accessibility

**HUD customization** — no-HUD presets, streamer mode, per-element toggles. Good defaults still come
first.

**Diegetic invention** — *Metro* puts the radiation counter and compass on the character's wrist;
*NieR: Automata* implements the HUD as chips the character equips.

**Redundant encoding** — critical information such as health shown as number, graphic, and audio
together, so low-vision and colorblind players are not excluded.

**Scaling and remapping** — HUD size adjustment, colorblind modes, key remapping, and reduced motion
are becoming baseline options rather than extras.

---

## Takeaways

1. UI is one part of UX — the visible surface, not the whole experience.
2. The four categories classify **how information is drawn**, not what it is; the HUD is a separate
   axis crossing all four.
3. Consistency compounds: one rule about color or position propagates through the entire interface.
4. Platform and genre set information density before any visual decision is made.
5. Even a health bar is a pipeline decision — who authors it, and in what tool, shapes how it is
   implemented.
