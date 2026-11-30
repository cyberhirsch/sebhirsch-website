---
title: "blenser: 27 Famous Lenses, One Night Shot"
date: 2026-10-28T12:00:00+01:00
draft: false
categories: ["Research & Development"]
tags: ["Blender", "Cycles", "OSL", "Lenses", "Optics", "Lens Flare", "Render Farm"]
featured_image: "featured.jpg"
lenses:
  - 'Helios-44 58 mm f/2'
  - 'Leitz Noctilux 50 mm f/1.2 Aspheric'
  - 'Canon 50 mm f/0.95 "Dream Lens"'
  - 'Nikon Z 58 mm f/0.95 S Noct'
  - 'Zeiss Biotar f/1.4 (Merte)'
  - 'Zeiss Planar 50 mm f/1.4'
  - 'Zeiss Sonnar f/2 (Bertele, 1931)'
  - 'Zeiss Tessar 50 mm'
  - 'Petzval Portrait Lens (1840)'
  - 'Leitz Summicron 50 mm f/2 (Mandler)'
  - 'Leica Summilux-M 50 mm f/1.4'
  - 'Leica Summilux-M 35 mm f/1.4 ASPH'
  - 'Leica APO-Summicron 43 mm f/2 ASPH'
  - 'Zeiss Distagon 35 mm f/1.4'
  - 'Taylor Hobson Speed Panchro f/2'
  - 'ARRI/Zeiss Master Prime 75 mm T1.3'
  - 'Leica Summilux-C 40 mm T1.4'
  - 'Pentax Super-Takumar 35 mm f/2'
  - 'Nikon AF-S 58 mm f/1.4G'
  - 'Sigma 50 mm f/1.4 DG HSM Art'
  - 'Sony FE 85 mm f/1.4 GM'
  - 'Canon RF 50 mm f/1.2L'
  - 'Cooke Anamorphic/i 40 mm'
  - 'Zeiss Master Anamorphic 50 mm'
  - 'DZOFilm 2× Anamorphic 37–75 mm'
  - 'Sirui 50 mm f/1.8 1.33× Anamorphic'
  - 'Atlas Mercury 42 mm 1.5× Anamorphic'
description: "Twenty-seven real lenses, from the 1840 Petzval to modern cinema anamorphics, ray traced from their patents inside a Cycles camera and rendered on the SheepIt farm: the same night shot through every one of them."
---

### The Project

blenser is a camera for Blender's Cycles renderer that is built from real lenses. Each lens comes from its
designer's own prescription, transcribed from the patent: every glass surface, its curvature, its glass type, its
spacing. The camera ray is traced through that glass surface by surface, at many wavelengths, and what comes out
is what the lens really does: bokeh that turns into cat's eyes towards the corners, colour fringes from the glass
dispersion, vignetting from the real clear apertures, distortion and focus breathing as designed.

Blender's own camera is a perfect pinhole with a perfect blur. The difference is easiest to see at night.

{{< compare before="alley-blender.jpg" after="alley-canon-rf-50.jpg" alt="A spray can on a bin in a night street" labels="Blender camera|Canon RF 50 mm f/1.2L" >}}

### The Ghost Reel

To see how differently lenses draw, I put twenty-seven well-known ones on the same shot: the same camera position, the
same focus at 1.66 m, each lens wide open. (The Petzval is the exception: its camera stands 2.9 m from the can,
focused at 2.86 m.) Twenty-two spherical lenses span 186 years, from the Petzval portrait
lens of 1840 through the Tessar, Biotar, Sonnar and Planar to the Noctilux, Canon's 50 mm f/0.95 "Dream Lens",
Nikon's Noct and today's Sony, Sigma and Canon primes, and cinema primes from Cooke, ARRI/Zeiss and Leica. Five are
anamorphic: Cooke, Zeiss Master Anamorphic, DZOFilm, Sirui and Atlas Mercury.

The street lamps were turned up so every lens throws its flare ghosts: the reflections between its glass surfaces.
Uncoated pre-war designs scatter big, soft rings across the frame; modern multi-coated glass keeps them faint.

Click any frame to browse all of them full screen; step with the arrow keys or swipe.

{{< lens-gallery dir="lenses" >}}

### Rendering on a Farm

Thirty lenses at 1920 × 1080 is a long night for one computer, so the reel went to
[SheepIt](https://www.sheepit-renderfarm.com), the free community render farm. SheepIt runs no Python, so the
whole reel had to live inside one .blend: one camera per lens with its lens shader compiled into the file, and
timeline markers that switch to the next camera on every frame. The farm renders it as an ordinary 30-frame
animation, to EXR so the light above white survives.

On the farm the 30 frames took 1 h 51 min of machine time and came back in 1 h 32 min. Most lenses rendered in one
to four minutes per frame; the slowest, an anamorphic zoom, took 21. Three lenses with extreme fields of view were
left out of the reel above, and five frames were rendered again: three lenses swapped for others, the
Petzval reframed, and the Nikon Noct at four times the samples with one change to its patent prescription: the clear
semi-diameter of its rear asphere is limited to 16 mm, an assumed baffle that the patent does not give.

The ghosts themselves are added afterwards, without noise: blenser finds the brightest lights in each EXR and
traces their ghost paths through that frame's lens.

{{< compare before="alley-ghosts-off.jpg" after="alley-ghosts-on.jpg" alt="Headlights through a Canon RF 50 mm" labels="Clean|With ghosts" >}}

### Two Hundred Lenses

The second batch put **200 lenses** on the same shot, from an 1866 Steinheil Aplanat to current mirrorless primes,
at 1,024 samples per pixel. SheepIt limits how long one frame may take, so every lens was rendered as four frames of
256 samples, each with a different random seed, and the four were averaged afterwards: 800 farm frames, 3 days
20 hours of machine time, back in 18 hours 22 minutes.

![The first 40 of 200 lenses, same shot, same focus distance](sheet-200.jpg)

Every lens here sits at the same camera position, so the field of view does the talking: the 178 mm Aero Ektar
and the 135 and 150 mm teles fill the frame with a single blurred can, the 28 mm wides take in the whole street.

### The Full Collection

These are a sample. blenser ships with **1,295 lenses**, from 1840 to 2026: every classic formula above
plus modern Sony, Canon, Nikon, Sigma, Samyang and Fujifilm primes and zooms, cinema primes and zooms, macros,
soft-focus lenses, smartphone camera modules and **19 anamorphics** from 1.33× to 2×. Each one is named the way
photographers search for it: by focal length, maker, year and patent.

### Download: Free for a Limited Time

The complete add-on with all 1,295 lenses is free to download for a limited time, before it comes to
[Superhive](https://superhivemarket.com/).

<div class="mt-8 mb-12">
    <a href="https://github.com/cyberhirsch/sebhirsch-website/releases/download/blenser-1.0.0/blenser-1.0.0.zip" class="inline-flex items-center px-8 py-4 text-lg font-bold text-white transition-all bg-primary-600 rounded-lg hover:bg-primary-500 hover:scale-105 shadow-xl shadow-primary-900/20">
        Download blenser 1.0.0 (27 MB) &nbsp; &rarr;
    </a>
</div>

- **Install:** in Blender, Edit > Preferences > Get Extensions, open the menu at the top right, choose Install from
  Disk… and pick the zip. Do not unzip it.
- **Needs:** Blender 5.0 or newer, tested in 5.2 and 5.3 (CPU), rendering with Cycles on the CPU or on an NVIDIA card with
  OptiX. CUDA, HIP, Metal and oneAPI cannot run these cameras.
- **License:** GNU GPL, version 3 or later.

### How to Use

Every panel, button and setting is described in the [full blenser documentation](/rnd/blenser-docs/).

**1. Open the lens browser.** Select your camera, press N in the 3D Viewport and open the **blenser** tab. The same
panel is also in Camera Properties, under **blenser Lens**. If a red warning shows, click **Fix**: it switches the
scene to Cycles, turns on Open Shading Language and turns off adaptive sampling, which would leave faint flare noisy.

**2. Pick a lens.** Type any part of its name: focal length, maker, lens name, year or patent number ("helios",
"58 mm", "1931", "noct"). Narrow the list by type and format, by a focal-length range, and sort it by focal length,
f-number, year or name. The drawing below the list is the lens's real cross-section. Click **Use Lens**.

![The blenser tab in the 3D Viewport sidebar: search, list, lens drawing and Use Lens](howto-1-pick.jpg)

The camera becomes a Cycles custom camera running that lens. The sensor width is set to the lens's format, and the
f-number to no wider than the lens's maximum. Switching to another lens keeps your effect settings.

**3. Render.** Use Rendered viewport shading or F12, on the CPU or on an NVIDIA card with OptiX. Focus works as on any
Blender camera: the Depth of Field focus distance or focus object. The bokeh, the colour fringes, the vignetting,
the distortion and the focus breathing all come from the lens itself.

![A Helios 44 on the camera in the Rendered viewport](howto-2-viewport.jpg)

**4. Shape the look.** The **Effects** panel starts with five presets, **Clean**, **Vintage**, **Flare**, **Dirty
Lens** and **Onion Rings**, then lists every setting:

- **Aperture:** f-number, number of blades, their roundness and rotation.
- **Focus:** a focus override in metres, and how strongly the lens breathes when it focuses.
- **Optics:** coating, Fresnel loss, dispersion, distortion and vignetting, each on or off; **Ideal Thin Lens**
  for a perfect lens of the same focal length to compare against.
- **Flare:** ghost strength, starburst and veiling glare.
- **Imperfections:** onion-ring bokeh from aspheric polishing, dust, smudge, scratches, and your own dirt map.

![The Effects panel with its presets, and the Ghosts & Glow panel below it](howto-3-effects.jpg)

**5. Ghosts & Glow.** Ghosts rendered inside the camera arrive as noise, one stray sample at a time. For stills, the
**Ghosts & Glow (Post)** panel adds them clean instead: click **Render with Ghosts & Glow**. blenser renders the frame,
finds its brightest lights, traces their ghosts through the lens and adds glow from the smudges and scratches you set.
The result appears as the image **blenser post** in any open Image Editor. **Ghost Strength** 1 is the lens's real
reflectance; **Light Threshold** and **Max Lights** choose which lights flare; **Quality** trades speed for
smoother ghost edges.

**6. Make your own lens.** The **Lens Editor** button above the lens list opens blenser's lens editor in your
browser. Blender serves it on your own machine, so it needs no internet connection and no separate install. Open
any lens of the library, or start a new one. Change radii, spacings and glasses in the surface table while the
drawing traces the rays. The line under the drawing gives focal length, back focus, f-number, exit pupil and the
on-axis spot size. **Save** keeps your version in your own lens folder; the shipped library is never changed.
**Build shader** turns it into a lens shader, and it appears in the lens list under **Your Lenses**, ready for
**Use Lens**. An edited library lens replaces the original in your list. The Lens Editor ships with the next update of
the add-on.

![The lens editor in the browser: a Helios 44 with its ray trace, lens data and surface table](howto-4-editor.jpg)

![A Cooke triplet from the 1895 patent, open in the lens editor](howto-5-editor-triplet.jpg)

**Render farms.** By default the lens shader is stored inside the .blend, so the file renders on machines without
blenser, such as SheepIt. Turn **Embed Shaders in the .blend** off in the add-on's preferences to link the shader file
instead.

Maker and product names identify the patented designs only. blenser is not affiliated with or endorsed by any lens
maker.

### Credits

Scene: Hidden Alley by Poly Haven (CC0). Glass data: refractiveindex.info (CC0). Flare method after Hullin et al.,
SIGGRAPH 2011.
