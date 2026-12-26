---
title: "Hostile Contact: Making a Space Combat Game"
date: 2026-12-26T09:00:00+01:00
draft: false
categories: ["Research & Development"]
tags: ["Game Development", "Unreal Engine", "Blender", "Generative AI", "Spaceships", "Making Of"]
featured_image: "featured-v1.jpg"
description: "The making of my space combat game for Unreal Engine 5.8: a human carrier fleet against the alien Venthari, built with AI workers and documented day by day."
progress:
  - {name: "Textures", value: 83, note: "Of the models so far: 15 of 21 ships, no rooms yet"}
  - {name: "Landing gear", value: 80, note: "8 modelled, rigged and painted"}
  - {name: "Tools", value: 77, note: "Generators, review page, texture pipeline"}
  - {name: "Weapons", value: 42, note: "20 of 32 modelled, 14 models painted and moving"}
  - {name: "Ships", value: 37, note: "21 of 42 ships and structures modelled"}
  - {name: "Characters", value: 20, note: "Written, not designed yet"}
  - {name: "Interiors", value: 14, note: "Cockpits and a hangar; 24 of 254 pieces for the rooms"}
  - {name: "Missions", value: 11, note: "All outlined, two in detail, none playable"}
  - {name: "Unreal gameplay", value: 11, note: "The flight code builds, missions and HUD are missing"}
  - {name: "Sound", value: 8, note: "Flight effects only"}
  - {name: "Dialogue", value: 2, note: "Two missions written, nothing recorded"}
---

### The Project

**Hostile Contact** is my space combat game for Unreal Engine 5.8. You are a pilot on a human carrier in a war
against the Venthari, an alien fleet of bronze and bone. You fly the missions, and between them you walk
through the ship and talk to the crew.

There is nothing to play yet. This page shows how the game is made, the good days and the mistakes.

### How It Is Made

- **Concept art** comes from image AIs, among them Midjourney, Gemini and Dreamina. I pick what fits.
- **Models and textures** are built by Claude, an AI, which writes and runs scripts in Blender. Each ship has its
  own worker, and a supervisor compares every round with the concept picture.
- **Decisions** are mine: which design, which colours, what goes back.

{{< compare before="freighter-art-v1.jpg" after="freighter-painted-v1.jpg" alt="Supply freighter: AI concept art and the painted game model" labels="Concept art|Game model" >}}

### Progress

Status of 26 December 2026. **Overall about 27 %**, weighted by how much each area matters for the finished game.
Finished models are not a finished game: none of the new ones has been tested in Unreal.

{{< progress-bars >}}

### Roadmap

1. **Story and design:** mostly done.
2. **Models:** in work. The alien fighters are the biggest gap.
3. **Textures:** in work. Of the modelled human ships one carrier is left, then the aliens.
4. **First ship in Unreal:** next.
5. **The first two missions,** with the rooms they need, playable from start to landing.
6. **The rest of the campaign.**

### Journal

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
