# **sq7\_ArtGenerations**

# **Autonomous Overnight Art Production Guide & Complete Prompt Library for Freefield**

**Project:** *Space Quest VII: Return of Roman Numerals* (Fan Game)  
**Target Server:** Freefield (`https://172.16.1.222:3003/#/`)  
**Style Anchor Baseline:** Confirmed modernized 1990s Sierra SVGA (Space Quest 6\) inked-and-painted 2D sci-fi comedy adventure style, anchored by the approved *Downtown Polysorbate LX* background, *Roger Wilco* turnaround/portrait sheet, *Dougie & Sheriff Robo* sheet, and the newly generated *The Flea Bag Hotel* bedroom (`feabag_hotel_bedroom01.jpg`).

# **Part 1: Autonomous Codex Agent Operating Instructions**

## **1.1 Mission & Execution Model**

You are acting as an autonomous overnight art-production agent generating the visual asset library for *Space Quest VII: Return of Roman Numerals* using the local Freefield instance at https\://172.16.1.222:3003/\#/.

Work methodically through batches in priority order:

* **Batch 1 — Milestone 1 Remaining Rooms & Cast (Act 1: Polysorbate LX):** Room 03 (*The Disco / Bar*), Room 04 (*Buschemi's Pawn Shop*), Room 05 (*Starport Concourse & Shuttle Bay*), Room 06 (*Starport Service Alley & Scrap Yard*), *Ambassador Beatrice Wankmeister*, *Stellar Santiago*, *Buschemi Pawnbroker*, *Brant & Cafe Customer 2*, *Gelder 5000 Robo-Pup & Space Punks*, and the *Milestone 1 Inventory Icon Sheet*.  
* **Batch 2 — Act 2 Environments & Cast (*Deltaur II* Sarien Dreadnought):** Rooms 07–12 (*Docking & Impound Bay*, *Main Concourse & HR Kiosk*, *Executive Mess Hall*, *Detention Wing*, *Intelligence Vault*, *War Room / Bridge*), *Field Marshal Krag-7 & High Chancellor Vexis*, *French Droid & Arnaut*, and *Digitized Sludge Vohaul*.  
* **Batch 3 — Act 3 Environments & Cast (ScumSoft–D.U.D. Corporate Foundry):** Rooms 13–18 (*Orbital Landing Pad & Airlock*, *Corporate Lobby & Cubicle Farm*, *R\&D Mad Science & Cloning Lab*, *Janitorial & Sanitation Sub-Level*, *Mainframe Server Core "The SQ7 Drawer"*, *DNA Transfer Chamber*), *Mad Scientists & Corporate Receptionist*, *Scrubbing-Bubble Vohaul & Astro-Chicken Vohaul*, and the *Act 2–3 Inventory & Prop Icon Sheet*.  
* **Batch 4 — Room States, Death Screens & Hero Cutscene Frames:** Lockdown/alert variants, classic Sierra death-screen stills, and key cutscene frames.

## **1.2 Freefield Usage Rules & Quality Guardrails**

| Category | Guardrail Specification | Execution Rule |
| :---- | :---- | :---- |
| **Primary App** | Style Reference (FLUX 3 Image Klein) | Use for primary generation to lock aesthetics to verified anchors. |
| **Sketch Pipeline** | Style Snap / Qwen Image Edit 2509 | Pass archival sketches through this model before final SVGA ink/paint pass. |
| **Environment Specs** | 16:9 Aspect Ratio | No characters, no UI/HUD, clear walkable floor pathfinding foreground. |
| **Character Specs** | 16:9 Aspect Ratio | Neutral dark slate background, front/side/back \+ 2 talking heads, no text. |
| **Icon Sheets** | 1:1 Aspect Ratio | Clean 3x3 layout, dark neutral background, high contrast, readable silhouettes. |
| **Error Handling** | Retry Limit & Telemetry | Single retry on muddy/drifted output; log failure to `failures.json` and advance. |

### **File Naming, Manifest & Server Recovery Discipline**

* Save every accepted output under a clean, deterministic filename matching its ID (e.g., `r03_disco_bar.png`, `char_beatrice_turnaround.png`, `death_r01_vibrating_bed.png`) alongside a `manifest.json` log recording prompt ID, Freefield app used, seed/parameters if exposed, timestamp, and file path.  
* If an image comes out muddy, over-smoothed, has garbled text, or drifts in style, regenerate once with a tighter prompt before moving on; log any unresolvable failures in `failures.json` rather than looping endlessly.  
* Pause cleanly if the Freefield server (`172.16.1.222:3003`) becomes unreachable or returns repeated 5xx errors, log the exact state, and resume on the next health check.

# **Part 2: Batch 1 — Milestone 1 (Act 1: Polysorbate LX)**

## **\[M1-RM-03\] Room 03 — The Disco / Bar (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of the interior of a seedy retro-futuristic alien Disco Bar on Polysorbate LX, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Dimly lit neon lounge with sticky checkerboard floor, glowing magenta and cyan tube lighting, and a curved chrome bar counter along the left stocked with glowing alien liquor bottles and a dirty glass. Key background details: a glowing retro arcade cabinet on the right labeled "ASTRO CHICKEN" with a loose humming back panel, a shadowed red-velvet VIP booth in the back corner with a small dropped metallic keycard glinting on the seat, and a small round corner cafe table near the front window showing dark rainy alien street outside. Rich magenta, cyan, and warm amber lighting, crisp ink lines and painterly brush textures, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[M1-RM-04\] Room 04 — Buschemi's Pawn Shop (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of the interior of Buschemi's Pawn Shop on Polysorbate LX, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Cramped, cluttered retro-futuristic junk shop packed floor-to-ceiling with eccentric sci-fi contraband and dusty shelves. Key background details: a scratched glass display counter on the left showcasing a sleek futuristic hoverboard, snazzy retro ray guns, and a squeaky metallic oil-bone; a messy floor bargain bin labeled "AS-IS / NO REFUNDS" containing a battered surplus JATO rocket booster and a lightly dented metallic orb of unstable ordnance; a suspicious spring-loaded antique boxing glove trap mounted on the ceiling directly above the counter; and barred front windows on the right looking out at the neon street. Warm cluttered tungsten lighting with cool neon spill from outside, crisp ink outlines, clear walkable wooden floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[M1-RM-05\] Room 05 — Starport Concourse & Shuttle Bay (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a grimy retro-futuristic Starport Concourse and Shuttle Bay on Polysorbate LX, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Industrial spaceport terminal with scuffed metal decking, overhead departure boards, and twin landing pads. Key background details: a cheesy "OBSOLETE ACRES" shuttle parked on the left with a visible fuel coupler hose, a sleek retro-futuristic "NEW AGE AIRSTREAM" spacecraft (streamlined mid-century camper-jet hybrid) on Pad B on the right with a scorched thruster housing, and a glowing security blast-door terminal along the back wall. Polluted teal, industrial gray, and warm amber lighting, crisp ink lines and painterly shading, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[M1-RM-06\] Room 06 — Starport Service Alley & Scrap Yard (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a polluted industrial Starport Service Alley and Scrap Yard on Polysorbate LX, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Narrow back-alley junkyard piled with rusted droid parts, surplus crates, and high-voltage utility conduits. Key background details: a glowing green toxic slime drainage trench cutting across the alley floor, a heavy chain-link scrap yard gate, and a bolted maintenance service vent leading toward the shuttle bay. Gritty teal, toxic lime-green, and amber hazard lighting, crisp ink outlines and painterly brush textures, clear walkable ground foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[M1-CH-01\] Ambassador Beatrice Wankmeister — Turnaround & Portraits (16:9)**

```
2D character turnaround and portrait reference sheet for Ambassador Beatrice Wankmeister, a smart, confident, poised woman in her early 30s with styled auburn-brown hair, modernized 1990s Sierra SVGA Space Quest 6 hand-painted adventure game art style. Wearing a tailored retro-futuristic StarCon diplomatic uniform in deep navy blue, crisp white, and gold trim with tall boots and holding a glowing temporal-division tablet. Showing front, side, and back full-body poses on the left plus two expressive close-up talking portraits on the right (one mildly exasperated with raised eyebrow, one warm confident smirk) on a clean neutral dark slate background, crisp ink outlines and painterly shading, no text labels.
```

## **\[M1-CH-02\] Stellar Santiago — Turnaround & Portraits (16:9)**

```
2D character turnaround and portrait reference sheet for Stellar Santiago, a sharp, athletic, charismatic StarCon science officer in her late 20s with dark hair in a practical sleek cut, modernized 1990s Sierra SVGA Space Quest 6 hand-painted adventure game art style. Wearing a fitted teal and charcoal StarCon science division jumpsuit with utility belt, sleek boots, and a compact silver subspace comms transceiver clipped to her hip. Showing front, side, and back full-body poses on the left plus two expressive close-up talking portraits on the right (one amused dry smile, one focused speaking into a headset) on a clean neutral dark slate background, crisp ink outlines and painterly shading, no text labels.
```

## **\[M1-CH-03\] Buschemi Pawnbroker — Turnaround & Portraits (16:9)**

```
2D character turnaround and portrait reference sheet for a fast-talking, shifty alien-planet pawnbroker with a wiry frame, wide expressive eyes, slicked-back thinning hair, and a mischievous squint, modernized 1990s Sierra SVGA Space Quest 6 hand-painted adventure game art style. Wearing a rumpled mustard-brown waistcoat over a rolled-up striped shirt, thick retro-futuristic appraiser loupe pushed up on his forehead, and stained apron pockets stuffed with junk. Showing front, side, and back full-body poses on the left plus two expressive comedic close-up talking portraits on the right (one skeptical squint, one greedy grin) on a clean neutral dark slate background, crisp ink outlines and painterly shading, no text labels.
```

## **\[M1-CH-04\] Brant & Cafe Customer 2 (Josh Mandel Cameo) (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing two NPCs side by side on a clean neutral dark slate background: on the left, Brant, a gruff, burly alien-humanoid space bartender with a stained apron, mechanical prosthetic forearm, and tired eyes polishing a filthy mug; on the right, a witty, bespectacled 1990s writer-type cafe customer in a rumpled casual jacket sitting with a lukewarm coffee mug and a blank notepad, looking wistfully comedic. Bold silhouettes, crisp ink lines and painterly shading, no text labels.
```

## **\[M1-CH-05\] Gelder 5000 Robo-Pup & Space Punks (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing three subjects on a clean neutral dark slate background: on the left, The Gelder 5000 Robo-Pup, a wheeled retro-futuristic mechanical guard dog with brass joints, antenna tail, and comical alert optics; in the center and right, two rebellious alien street punks in spiked sci-fi jackets and neon mohawks with attitude. Bold silhouettes, crisp ink lines and painterly shading, no text labels.
```

## **\[M1-IC-01\] Milestone 1 Inventory Item Icon Sheet (1:1)**

t  
2D point-and-click adventure game inventory item icon sheet arranged in a clean 3x3 grid on a solid dark slate background, modernized 1990s Sierra SVGA Space Quest 6 hand-painted inked style with crisp outlines and bold readable silhouettes. Top row: (1) wooden janitor mop handle, (2) fizzy neon-green "Grease-Cola" soda can, (3) gleaming platinum punk chain. Middle row: (4) colorful retro-futuristic hoverboard, (5) snazzy chrome ray gun with glowing coils, (6) chunky metallic squeaky oil-bone dog toy. Bottom row: (7) beat-up red surplus JATO rocket booster with hazard stripes, (8) lightly dented metallic orb of unstable ordnance with a tiny blinking red LED, (9) sleek silver StarCon comms transceiver. Consistent lighting, clean spacing between icons, no text labels.

````

## Part 3: Batch 2 — Act 2 (Deltaur II Sarien Dreadnought)

### [A2-RM-07] Room 07 — Docking & Impound Bay (16:9)

```text
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a massive Sarien capital dreadnought docking and impound bay, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Towering crimson-and-gunmetal military hangar bay with dramatic overhead light beams and heavy security grids. Key background details: the iconic Aluminum Mallard spacecraft held behind a humming red laser containment grid, a battered New Age Airstream towed onto a side pad, a laundry and uniform chute with a spilled pile of red Sarien jumpsuits, and a solemn bronze plaque honoring the original Deltaur. Crisp ink outlines and painterly shading, clear walkable deck foreground, flat 2D adventure game perspective, no characters, no UI.
````

## **\[A2-RM-08\] Room 08 — Dreadnought Main Concourse & HR Kiosk (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a Sarien dreadnought main concourse humorously retrofitted with 1990s corporate office cubicles, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Classic red-steel military corridor merged with beige cubicle dividers, fluorescent overhead panels, and a glowing HR & Compliance kiosk terminal. Key background details: a bold wall poster reading "REPORT SUSPICIOUS MOPS", a corporate compliance terminal, a vending kiosk, and two heavy north lift doors. Crisp ink lines and painterly brush textures, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A2-RM-09\] Room 09 — Executive Mess Hall & Officer's Lounge (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a Sarien dreadnought executive mess hall and pretentious officer's lounge, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Sleek dark-metal military dining room divided by red velvet ropes and a small bistro bar counter with glowing bottles and foamy plating dishes. Key background details: a counter holding a bottle of vintage acid-wine, a corporate synergy memo board on the wall, and military mess tables. Crisp ink outlines and painterly shading, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A2-RM-10\] Room 10 — Detention Wing & Security Checkpoint (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a high-tech Sarien dreadnought detention wing and brig corridor, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Heavy armored security corridor lined with glowing energy-field brig cells, a wall-mounted detention override console, and a confiscated StarCon evidence locker. Crisp ink lines and painterly brush textures, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A2-RM-11\] Room 11 — Sarien Intelligence Vault ("File 00-Wilco" Chamber) (16:9)**

t  
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a high-security Sarien intelligence vault and archival server chamber, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Towering banks of glowing data servers, archival holographic displays, a central projector dais, an exposed high-voltage bus panel, and a diagnostic override switch. Crimson, slate, and electric-blue sci-fi lighting with crisp ink outlines and painterly shading, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.

````

### [A2-RM-12] Room 12 — Sarien War Room / Bridge Overlook (16:9)

```text
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a grand Sarien dreadnought war room and command bridge overlooking deep space and a swirling nebula, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Sweeping viewports, tactical command consoles cluttered with corporate pie charts and whiteboards, a subspace relay terminal, and a prominent red self-destruct button under a flip cover. Crisp ink outlines and painterly shading, clear walkable bridge floor foreground, flat 2D adventure game perspective, no characters, no UI.
````

## **\[A2-CH-01\] Field Marshal Krag-7 & High Chancellor Vexis (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing two Sarien leaders side by side on a clean neutral dark slate background: on the left, Field Marshal Krag-7, a broad-shouldered Sarien Old Guard commander in classic bulky crimson-and-black war armor, horned/visored helmet, and stern battle-scarred expression; on the right, High Chancellor Vexis, a sleek Sarien Corporate Modernizer executive in charcoal-and-crimson tailored armor with a crisp corporate sash and smug smirk. Bold silhouettes, crisp ink lines and painterly shading, no text labels.
```

## **\[A2-CH-02\] French Droid & Arnaut (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing two droids side by side on a clean neutral dark slate background: on the left, a pompous French Droid waiter/protocol automaton with a tilted beret, articulated chrome arms holding a serving tray, and haughty expression; on the right, Arnaut, a massive, boxy, heavily armored robotic enforcer with glowing optics and industrial hydraulic limbs. Bold silhouettes, crisp ink lines and painterly shading, no text labels.
```

## **\[A2-CH-03\] Digitized Sludge Vohaul (Hologram & Mech-Frame) (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing Sludge Vohaul's Act 2/3 villainous forms on a clean neutral dark slate background: on the left, a translucent cyan-and-violet holographic projection of Sludge Vohaul's iconic sinister, goggled, scowling face with scanline flicker; on the right, Sludge Vohaul mounted inside a clunky, tube-festooned cybernetic mech-frame with glowing console indicators. Crisp ink outlines and painterly shading, no text labels.
```

# **Part 4: Batch 3 — Act 3 (ScumSoft–D.U.D. Corporate Foundry)**

## **\[A3-RM-13\] Room 13 — Orbital Landing Pad & Maintenance Airlock (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of an orbital corporate landing pad and maintenance airlock in space, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Brutalist 1990s space-office helipad with a large glowing "SCUMSOFT - D.U.D." sign against a starfield, the Aluminum Mallard docked on the pad, a maintenance closet holding a plunger and keyring, a surplus crate with a mini-JATO booster, and an airlock control panel. Crisp ink lines and painterly shading, clear walkable pad foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A3-RM-14\] Room 14 — ScumSoft–D.U.D. Corporate Lobby & Cubicle Farm (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a fluorescent-lit 1990s corporate software lobby and cubicle farm in orbit, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Rows of beige CRT monitors and low office cubicles, a reception desk with a potted rubber tree beside it, a breakroom alcove with a crusty 4-day-old coffee pot, a corporate merger plaque on the wall, and locked north security doors. Crisp ink outlines and painterly brush textures, clear walkable office floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A3-RM-15\] Room 15 — R\&D Mad Science & Cloning Lab (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a chaotic sci-fi mad-science and cloning laboratory, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Bubbling green cloning vats with floating silhouettes, specimen tanks holding strange alien creatures, a bio-containment cage with a glowing DNA vial, a PA override panel, and sparking lab consoles. Crisp ink lines and painterly shading, clear walkable lab floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A3-RM-16\] Room 16 — Janitorial & Sanitation Sub-Level (16:9)**

```
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a gritty industrial janitorial and sanitation sub-level beneath a space foundry, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Maze of heavy pressurized pipes, a floor drain grate, a main sanitation pressure valve wheel, and a maintenance crawl-duct grate. Rich industrial shadows, warm pipe-gauge highlights, crisp ink outlines and painterly shading, clear walkable grate/floor foreground, flat 2D adventure game perspective, no characters, no UI.
```

## **\[A3-RM-17\] Room 17 — Mainframe Server Core ("The SQ7 Drawer") (16:9)**

t  
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a towering 1990s mainframe server core room, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Massive spinning tape drives, blinking server racks, a cooling intake vent, a central operator console, a north lift to the DNA chamber, and a distinct metal filing cabinet drawer labeled "SQ7" beside a detachable backup server core. Crisp ink lines and painterly shading, clear walkable floor foreground, flat 2D adventure game perspective, no characters, no UI.

````

### [A3-RM-18] Room 18 — The DNA Transfer Chamber (16:9)

```text
Hand-painted 2D point-and-click sci-fi comedy adventure game background of a dramatic sci-fi cloning and DNA transfer chamber overlooking space, modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style. Elevated central DNA transfer dais with glowing helix conduits, a DNA template input slot, a sanitation backflow vent nozzle, and an emergency launch chute with a glowing launch lever. Bold comedic sci-fi lighting, crisp ink outlines and painterly shading, clear walkable chamber floor foreground, flat 2D adventure game perspective, no characters, no UI.
````

## **\[A3-CH-01\] Mad Scientists & Corporate Receptionist (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing three characters on a clean neutral dark slate background: on the left, a wild-haired mad scientist in a stained white lab coat holding a glowing beaker; in the center, a weary second mad scientist with thick goggles; on the right, a deadpan corporate receptionist in sharp 1990s business attire with an enigmatic expression. Bold silhouettes, crisp ink lines and painterly shading, no text labels.
```

## **\[A3-CH-02\] Scrubbing-Bubble Vohaul & Astro-Chicken Vohaul (16:9)**

```
2D character concept art sheet in a modernized 1990s Sierra SVGA Space Quest 6 hand-painted sci-fi comedy adventure game art style showing two absurd climax gag forms on a clean neutral dark slate background: on the left, a furious, neon-green scrubbing-bubble blob with Sludge Vohaul's scowling eyebrows, goggle motif, and tiny villainous cape; on the right, a giant, indignant, cybernetic Astro Chicken wearing Vohaul's sinister scowl and chest harness. Crisp ink outlines and painterly shading, no text labels.
```

## **\[A3-IC-01\] Act 2–3 Inventory & Key Prop Icon Sheet (1:1)**

```
2D point-and-click adventure game inventory and prop icon sheet arranged in a clean 3x3 grid on a solid dark slate background, modernized 1990s Sierra SVGA Space Quest 6 hand-painted inked style with crisp outlines and bold readable silhouettes. Top row: (1) ill-fitting red Sarien uniform with lanyard, (2) bottle of vintage acid-wine, (3) glowing diplomatic decryptor device. Middle row: (4) trophy bay laser override keycard, (5) heavy iron toilet plunger, (6) custodial keyring. Bottom row: (7) mug of dark 4-day-old office coffee with rising fumes, (8) coiled rubber hose, (9) glowing glass vial of Astro Chicken DNA. Consistent lighting, clean spacing between icons, no text labels.
```

# **Part 5: Batch 4 — Room States, Death Screens & Key Cutscene Frames**

## **\[FX-ST-02\] Room 02 Lockdown State — Downtown Polysorbate LX (16:9)**

t  
Hand-painted 2D point-and-click sci-fi comedy adventure game background based on Downtown Polysorbate LX in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, updated to a sector lockdown state with flashing crimson emergency beacon light, glowing red security barrier tape across the east starport street, and tense dramatic shadows while keeping the clear walkable street foreground, no characters, no UI.

````

### [FX-DT-01] Death Screen 01 — Magic-Fingers Vibrating Bed Overload (16:9)

```text
Hand-painted 2D sci-fi comedy adventure game death scene frame based on The Flea Bag Hotel room in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing a coin-operated motel bed shaking violently with bright blue electrical arcs, sparking wires, and a comical cloud of beige dust, dramatic comedic lighting, crisp ink lines and painterly shading, no UI text.
````

## **\[FX-DT-02\] Death Screen 02 — Sheriff Robo Lockdown Vaporization (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame in Downtown Polysorbate LX in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing a bright crimson laser blast beam firing across the street with dramatic sparks and a smoking pair of boots left on the pavement, crisp ink lines and painterly shading, no UI text.
```

## **\[FX-DT-03\] Death Screen 03 — Pan-Galactic Degreaser Mishap (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame inside The Disco Bar in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing a glowing iridescent green-and-cyan puddle on the bar counter with a smoking glass and dramatic comedic neon rim lighting, crisp ink lines and painterly shading, no UI text.
```

## **\[FX-DT-04\] Death Screen 04 — Pawn Shop Boxing Glove Trap (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame inside Buschemi's Pawn Shop in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing a coiled spring-loaded boxing glove snapped extended across the counter with a shattered glass display case and flying junk, crisp ink lines and painterly shading, no UI text.
```

## **\[FX-DT-08\] Death Screen 08 — HR Compliance Quiz Trapdoor (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame in the Sarien dreadnought concourse in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing an open floor trapdoor beneath an HR kiosk with a bright red "INCORRECT" glow and swirling industrial chute below, crisp ink lines and painterly shading, no UI text.
```

## **\[FX-DT-12\] Death Screen 12 — Bridge Self-Destruct Overload (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame on the Sarien dreadnought bridge in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing warning klaxons, flashing red console alarms, and a blinding fiery explosion filling the viewport outside, crisp ink lines and painterly shading, no UI text.
```

## **\[FX-DT-17\] Death Screen 17 — Mainframe FORMAT C: Floor Deletion (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game death scene frame inside the Mainframe Server Core in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing missing checkerboard/grid floor textures with a digital wireframe void opening beneath the server racks and a CRT screen displaying "FORMAT C:", crisp ink lines and painterly shading, no UI text.
```

## **\[FX-CS-01\] Cutscene Frame — JATO-Boosted New Age Airstream Launch (16:9)**

```
Hand-painted 2D sci-fi comedy adventure game cutscene frame in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing the retro-futuristic New Age Airstream spacecraft blasting upward through polluted alien clouds with a roaring fiery JATO rocket booster plume and dramatic speed lines, crisp ink outlines and painterly shading, no UI text.
```

## **\[FX-CS-02\] Cutscene Frame — Act 3 Climax Unstable Ordnance Dud Moment (16:9)**

t  
Hand-painted 2D sci-fi comedy adventure game cutscene frame inside the DNA Transfer Chamber in a modernized 1990s Sierra SVGA Space Quest 6 inked-and-painted style, showing a dented metallic orb of unstable ordnance resting harmlessly on the floor with its tiny battery hatch popped open and a single dim red LED blinking, dramatic comedic spotlighting, crisp ink lines and painterly shading, no UI text.