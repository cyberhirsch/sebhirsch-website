---
title: "Hostile Contact: Making a Space Combat Game"
date: 2026-12-26T09:00:00+01:00
draft: false
categories: ["Research & Development"]
tags: ["Game Development", "Unreal Engine", "Blender", "Generative AI", "Spaceships", "Making Of"]
featured_image: "featured-v1.jpg"
description: "The making of my space combat game for Unreal Engine 5.9: a human carrier fleet against the alien Venthari, built with AI workers and documented day by day."
progress:
  - {name: "Textures", value: 88, note: "Of the models so far: 23 of 29 ships and structures"}
  - {name: "Landing gear", value: 80, note: "8 modelled, rigged and painted"}
  - {name: "Tools", value: 77, note: "Generators, review page, texture pipeline"}
  - {name: "Ships", value: 54, note: "29 of 43 ships and structures modelled, 6 in Unreal"}
  - {name: "Weapons", value: 42, note: "20 of 32 modelled, 14 models painted and moving"}
  - {name: "Interiors", value: 32, note: "The rooms of the first mission are built, with some stand-ins"}
  - {name: "Characters", value: 29, note: "Written, faces chosen as concept art; mannequins in the game"}
  - {name: "Missions", value: 12, note: "All outlined, two in detail, the first one playable"}
  - {name: "Unreal gameplay", value: 44, note: "Flight, mission events, ship scenes and dialogue run; counted for the first two missions"}
  - {name: "Sound", value: 42, note: "Flight effects, radio, provisional voices; no music yet"}
  - {name: "Dialogue", value: 3, note: "Two missions written, one with provisional AI voices"}
---

### The Project

**Hostile Contact** is my space combat game for Unreal Engine 5.9. You are a pilot on a human carrier in a war
against the Venthari, an alien fleet of bronze and bone. You fly the missions, and between them you walk
through the ship and talk to the crew.

The first mission runs as an early test version. This page shows how the game is made, the good days and the mistakes.

### How It Is Made

- **Concept art** comes from image AIs, among them Midjourney, Gemini and Dreamina. I pick what fits.
- **Models and textures** are built by Claude, an AI, which writes and runs scripts in Blender. Each ship has its
  own worker, and a supervisor compares every round with the concept picture.
- **Decisions** are mine: which design, which colours, what goes back.

{{< compare before="freighter-art-v1.jpg" after="freighter-painted-v1.jpg" alt="Supply freighter: AI concept art and the painted game model" labels="Concept art|Game model" >}}

### Progress

Status of 1 January 2027. **Overall about 41 %**, weighted by how much each area matters for the finished game.
The jump comes from the first playable mission: many parts count only once they run in Unreal. Most of the game is
still ahead.

{{< progress-bars >}}

### Roadmap

1. **Story and design:** mostly done.
2. **Models:** in work. The alien fighters are the biggest gap.
3. **Textures:** in work. Of the modelled human ships one carrier is left. The first alien is painted, five more wait.
4. **First ships in Unreal:** in work. Six are in.
5. **The first two missions,** with the rooms they need: the first one is playable, with mannequins and other stand-ins.
6. **The rest of the campaign.**

### Journal

#### 1 January 2027: The First Mission

The first mission can be played from start to end. You arrive on the carrier, walk through the ship, get your briefing,
fly the mission, land and walk back to your bunk. Much of it was put together last night by several AI workers, while I
slept. On New Year's Day I played it through for the first time. It took about 45 minutes and did not crash.

![The title menu, picture from the game](game-title-v1.jpg)

The wall and furniture kit has become real rooms: a shuttle bay, corridors, a bunk room, a ready room and a sick bay.

![The main street on deck 5, picture from the game](game-street-v1.jpg)

![A bunk room for four, picture from the game](game-bunk-room-v1.jpg)

Six of the ship models are in Unreal now. The Swift, the interceptor you fly, waits in the hangar. The crew
are still white mannequins.

![The Swift in the hangar, picture from the game](game-hangar-v1.jpg)

From here you launch. The cockpit works: speed, radar, shields and missiles are live displays.

![On the catapult, seen from the cockpit, picture from the game](game-launch-v1.jpg)

![On patrol, past a planet, picture from the game](game-planet-v1.jpg)

The crew can talk, too. The voices are made by an AI and are provisional.

Before my turn, a test pilot, a small program, played the whole mission. It took 37 minutes and never got stuck.
There are also first packaged versions for Windows and Mac, which run without the Unreal editor. Nobody has played one
of them to the end yet.

What went wrong:

- One wall of the bunk room was missing. Behind it were the stars.
- My landing took three minutes. I flew past the carrier and lost sight of her bow.
- In the whole fight I never lost any hull. The enemies now get better aim and decide faster. That is built, but not
  played yet.
- The graphics driver gave up twice during the night, with several jobs on one card. Now the jobs take turns.

#### 31 December 2026: The First Planets

The game gets its first worlds. They come from a planet generator, another project of mine. It computes a whole
planet from a seed and a list of settings: mountains, seas, air, clouds and plants. Claude wrote the settings, two
versions for each of three planets. I have not chosen yet, and none of them has been in Unreal.

This is the desert planet. Version A is bright, with layered canyon walls. Version B is darker, with high cliffs.

{{< compare before="planet-desert-a-v1.jpg" after="planet-desert-b-v1.jpg" alt="The desert planet on the ground, two versions from the planet generator" labels="Version A|Version B" >}}

The blue planet has to look good from orbit. Version A mixes land and sea, version B has one large continent.

{{< compare before="planet-blue-a-v1.jpg" after="planet-blue-b-v1.jpg" alt="The blue planet from orbit, two versions from the planet generator" labels="Version A|Version B" >}}

The third one has dry hills and silver-green trees, under a violet sky.

![The hill planet, version B, seen from 25 m above the ground](planet-hills-v1.jpg)

What went wrong:

- In the first pictures the colours were too strong, and the blue planet had too much cloud. They were made again.
- The trees are still simple. These are previews from the generator, not pictures from the game.
- The generator cannot make gas giants or cities. They have to come from somewhere else.

#### 29 December 2026: Metal That Looks Like Metal

No new ship this time, but the old ones look better. I looked at an engine in our 3D viewer and missed the metal. The
textures were fine. The viewer ignored the part that says what is metal, and drew everything as plastic. This is the
Mastiff before and after the fix, with the same model and the same light. Look at the ring around the engine intake.

{{< compare before="mastiff-metal-before-v1.jpg" after="mastiff-metal-after-v1.jpg" alt="HF-12 Mastiff in the 3D viewer, before and after the metal fix" labels="Before|After" >}}

The barrels of the main gun look like steel now, not like grey plastic.

{{< compare before="main-gun-metal-before-v1.jpg" after="main-gun-metal-after-v1.jpg" alt="Triple main gun in the 3D viewer, before and after the metal fix" labels="Before|After" >}}

About 400 preview pictures had to be made again. Some pictures further down on this page are older than the
fix.

There is also a new tool, a star map. It shows the real stars around the Sun: about 8,100 stars and brown dwarfs and
515 known planets, in a cube 150 light years wide. The game could use real stars as places.

What went wrong:

- Real metal mirrors its surroundings. In our dark test studio, the inside of a nozzle is now darker than before.
- Raw star data cannot be trusted. The big catalogue has more than two million entries that only seem to be near, so
  the map starts from a list that astronomers have checked.

#### 28 December 2026: A Scout, a Jump Gate and Fifteen Animals

The Nightjar is a model now. The big ring at her bow is a listening sensor and can turn: it is a part of its
own, tested every five degrees so that it touches nothing.

![R-5 Nightjar, the new scout, 15 m long](nightjar-v1.jpg)

The first version was too far from the concept, so I sent it back. This is the second one next to the sheet.

{{< compare before="nightjar-side-art-v1.jpg" after="nightjar-side-v1.jpg" alt="R-5 Nightjar from the side: AI concept art and the painted game model" labels="Concept art|Game model" >}}

The jump gate is finished too. The sheet says 1,000 m across, but I decided on 1,600 m. The opening is almost a
kilometre wide.

{{< compare before="jump-gate-art-v1.jpg" after="jump-gate-v1.jpg" alt="Jump gate: AI concept art and the painted game model" labels="Concept art|Game model" >}}

A new tool builds alien animals. They have hard plates over soft skin, like insects and crabs, and each one is made for
the place it lives in: long thin legs in a wetland, thick plates on a lava field. Some float on large sails. Fifteen are
exported so far, with a skeleton and two movements each. They are not in the game yet.

![Six of the fifteen animals, made by the generator](creatures-v1.jpg)

The Wayfarer got new windows: 1,650 of them, in rows cut into the hull. Behind the glass are small painted rooms, and a
shader gives them depth. So far it runs in a browser test, not in Unreal.

![New windows on the Wayfarer, with rooms behind the glass](wayfarer-windows-v1.jpg)

Inside the carrier, the heavy doors now slide into the wall instead of swinging open.

What went wrong:

- The four views on the Nightjar sheet do not fit together. From the front you can see through the ring, from the side
  there is a joint in the way. The model has the joint.
- Four units on the jump gate look like guns, but the gate is unarmed. That is still open.
- Some of the random animals could have crossed their own legs. Now every new animal takes a few steps unseen before it
  is shown, and its build is corrected.

#### 27 December 2026, Evening: Two Shipyards

The human fleet has a shipyard now: two orbital docks. The big one is 2,390 m long and takes a whole carrier.

{{< compare before="shipyard-art-v1.jpg" after="shipyard-v1.jpg" alt="Orbital shipyard, the large dock: AI concept art and the game model" labels="Concept art|Game model" >}}

The small one is 842 m long, for destroyers and freighters. Both are built like a construction kit: 85 different parts,
placed about 11,300 times. That keeps the files small, and one better part improves the whole dock.

![The small dock, 842 m long](shipyard-small-v1.jpg)

The Gnat is a Venthari drone, 7 m long, and the first alien with finished textures.

{{< compare before="gnat-art-v1.jpg" after="gnat-v1.jpg" alt="Gnat, a Venthari drone: AI concept art and the painted game model" labels="Concept art|Game model" >}}

The Owl changed jobs. With three turrets she is no scout, so I made her a gunship, and the fleet needed
a new scout: the R-5 Nightjar. Twelve AI pictures in three directions came first, then I chose this sheet, also made with AI.
There is no model yet.

![R-5 Nightjar, the new scout: AI concept art, no model yet](nightjar-art-v1.jpg)

The review page got better too. I can fly around a model with the keyboard, paint on the picture and send it as
feedback to the AI worker. Canopy glass is clear now.

Still in work: a jump gate, the cockpits and new canopies.

What went wrong:

- We parked eight ships in the docks as a test. All fit, but one touches two hanging crane arms on her way out. They
  have to fold up first.
- The concept sheet of the big dock contradicts itself: the crane stands on one side in one view and on the other side
  in the next. We had to pick one.

#### 27 December 2026: Four Ships and a Corridor

Four new ships, each from concept art to a painted game model in one day. The first is the Owl, a gunship with
three turrets. She flies for the navy, so she wears grey, navy blue and yellow instead of the light blue of her
concept.

{{< compare before="owl-art-v1.jpg" after="owl-v1.jpg" alt="G-2 Owl, the gunship: AI concept art and the painted game model" labels="Concept art|Game model" >}}

The Finch is a trainer for two, cadet in front, instructor behind. She keeps the white of her concept.

{{< compare before="finch-art-v1.jpg" after="finch-v1.jpg" alt="T-3 Finch, the trainer: AI concept art and the painted game model" labels="Concept art|Game model" >}}

The Patience is an old freighter, 520 m long. Her rust is different on each side.

{{< compare before="patience-art-v1.jpg" after="patience-v1.jpg" alt="Patience, an old freighter: AI concept art and the painted game model" labels="Concept art|Game model" >}}

The Wayfarer is a former passenger liner, 640 m long, with more than 1,300 small windows.

![The Wayfarer, a former passenger liner](wayfarer-v1.jpg)

The carrier also gets an inside. A kit of 42 pieces on a 3 m grid is ready, with textures: walls, doors, floor,
ceiling, bunks, tables, chairs. Stairs, a lift and the first parts of the hangar fit to it. No room is put together yet;
this is a test corridor.

![Test corridor built from the interior kit](corridor-v1.jpg)

What went wrong:

- The first concept pictures of the hangar looked like a warehouse of today. Now there is a rule: everything
  inside must look as if the same shipyard had built it. Seventeen pictures were made again.
- The hangar floor showed a pattern, because every plate looked the same. Turning the plates by quarter turns
  and mixing the texture with itself hides it.
- The missile loader grips from above, and there is too little room under our heavy fighter. That is still open.

#### 26 December 2026: Colour

The human fleet gets its paint. The rule is 60 / 30 / 10: one main colour, one for large panels, one accent. I started
with light grey, steel blue and amber. Then I looked at the freighter concept again and changed to dark
grey, navy blue and yellow.

{{< compare before="swift-light-v1.jpg" after="swift-dark-v1.jpg" alt="SF-7 Swift, the interceptor" labels="First scheme|New scheme" >}}

The change was cheap because the colour is not in the texture. The hull is painted in one neutral grey with all its
dirt and wear, and a mask says which colour goes where. New colours need no new bake. Only military ships wear
this scheme; civilian ships keep the colours of their concept art. Fifteen ships are painted so far.

![B-4 Halberd, the bomber](halberd-v1.jpg)

![HF-12 Mastiff, the heavy fighter](mastiff-v1.jpg)

![The destroyer Intrepid, 320 m long](intrepid-v1.jpg)

![The carrier Lexington, 887 m long](lexington-v1.jpg)

![A mining ship and a farm ship in their own colours](civilian-ships-v1.jpg)

Weapons and landing gears got the same paint. The fourteen weapon models also move now: they turn, raise their
barrels, recoil, open hatches and reload.

![Main gun, gatling turret and missile launcher](weapons-v1.jpg)

![Two of the eight landing gears, with doors and plated bodies](landing-gear-v1.jpg)

#### 23 to 25 December 2026: A Fleet, Then Its Parts

Twenty ships were modelled in one night, one AI worker per ship. On the 25th the ten largest
got their UVs and separate turrets and engines. Eight landing gears, fourteen weapons and four cockpits
followed.

{{< compare before="prospector-art-v1.jpg" after="prospector-model-v1.jpg" alt="Prospector, a mining craft: AI concept art and the model, still without textures" labels="Concept art|Model" >}}

The aliens are bronze. This is the first material test on one of their ships, not the final texture.

{{< compare before="hive-art-v1.jpg" after="hive-model-v1.jpg" alt="Venthari Hive: AI concept art and the material test on the model" labels="Concept art|Material test" >}}

What went wrong:

- The carrier passed its review with more than 2,400 parts turned inside out. The check could not see it; a worker on
  another ship found it. Now every ship is tested for it.
- On 18 of 20 ships, surfaces lay in exactly the same place, which flickers in a game engine.
- One ship was sent back for a broken hull that was fine. Our own 3D viewer lost precision on ships longer than about a
  kilometre.
