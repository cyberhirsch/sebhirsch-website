---
title: "TYP3D: A Font Format for 3D Letters"
date: 2026-12-31T12:00:00+01:00
draft: false
categories: ["Research & Development"]
tags: ["Blender", "3D Fonts", "Typography", "glTF", "PBR", "Neon", "File Format"]
featured_image: "featured.jpg"
description: "The .t3d format packs a complete 3D typeface into one file: modelled letters, PBR textures, kerning, colours you can change and built-in animation. With a Blender add-on to type with it."
---

### The Project

A font file holds flat outlines. If you want letters made of neon tubes, riveted steel or hammered gold, you
extrude the outline, build the materials, place the rivets, and do it all again for the next word. You can buy
3D alphabets, but those are loose models: no kerning, no spacing, no typing.

**TYP3D** closes that gap. A `.t3d` file is a whole 3D typeface in one file. You load it, type, and get finished,
textured letters with correct spacing.

Each letter in the picture below comes from a different `.t3d` font.

![TYP3D set in five fonts: riveted iron, hammered gold, neon, marquee bulbs and armour plate](hero.jpg)

### What Is in the File

- **The letters** as real geometry, not just extruded outlines. A letter can be a neon tube with clamps and
  electrodes, or a plate with screws and lights.
- **PBR materials and textures:** colour, normal, roughness, metal and glow.
- **Metrics and kerning,** so AV and To sit as they should.
- **Room for five alternates per letter,** so two identical letters next to each other need not look cloned.
- **Up to five colours you can change,** for example the light of a neon tube or the tint of the paint.
- **Animation clips,** such as a neon sign that flickers on.

Underneath, a `.t3d` is an ordinary binary glTF 2.0 file with one extra block for the font data. Rename it to
`.glb` and a glTF viewer shows the alphabet as a specimen sheet.

### Neon

So far there are 21 neon fonts, from diner script to seven-segment display. One of them also sets Japanese. These
are twelve of them:

![Twelve neon fonts, each with its own sign](signs.jpg)

The colour belongs to the text, not to the font. Change it and the light on the wall changes too:

{{< compare before="pink.jpg" after="green.jpg" alt="The same font and text with another tube colour" labels="As stored|Changed" >}}

A clip describes how one letter switches on. The add-on spreads it over the word, and each letter gets its own
start and its own flicker. Longer or shorter, the keys are retimed to fit.

<video src="switch-on.mp4" autoplay muted loop playsinline style="width:100%;border-radius:8px"></video>

### Metal, Bulbs and Armour

![Hammered gold, chiselled with a central ridge](gold.jpg)

![Cast iron plates with rivets](rivets.jpg)

![Marquee letters with light bulbs](marquee.jpg)

![Armour plate, drawn for the game Hostile Contact](plate.jpg)

The armour font started as the title of [Hostile Contact](/projects/hostile-contact/), a space combat game. It now has
upper and lower case, digits and the usual symbols.

### Typing in Blender

The add-on loads a font and creates live text. Press Tab and type in the viewport, with a caret, selection, copy
and paste. The spacing keys are the ones Adobe users know: Alt with the arrow keys kerns the pair at the caret, or
tracks the selected range. Tracking, leading, colours, a typewriter reveal and a wave can all be keyframed. When the
text is final, one button turns it into ordinary meshes.

### Status

The format is at version 1.5 and the add-on at 1.6, tested in Blender 5.2. Neither is available for download yet.

What does not work yet:

- **Blender only.** No other program reads the font data so far. Elsewhere you get the letters as models, or you
  export the finished text from Blender.
- **No text on a curve,** no colours per letter and no automatic line breaks.
- **Big files.** The fonts shown here are between 12 and 65 MB, because the textures travel with them.

Would you use a font like this, or is there a material you are missing? [Tell me](/contact/).

### Credits

- The riveted font is based on [Alfa Slab One](https://fonts.google.com/specimen/Alfa+Slab+One) and the marquee font
  on [Bungee](https://github.com/djrrb/Bungee), both under the SIL Open Font License.
