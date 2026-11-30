---
title: "blenser Documentation"
date: 2026-11-30T20:00:00+01:00
draft: false
build:
  list: never
categories: ["Research & Development"]
tags: ["Blender", "Cycles", "OSL", "Lenses", "Optics", "Documentation"]
featured_image: "featured.jpg"
description: "The complete manual for blenser, the Blender add-on that renders through 1,295 real lens prescriptions: installation, the lens browser, every effect setting, Ghosts & Glow, the Lens Editor and render farms."
---

blenser turns a Blender camera into a real lens. Each of its 1,295 lenses is the designer's own prescription,
transcribed from the patent, and every camera ray is traced through that glass surface by surface at many
wavelengths. This page documents every panel, button and setting of blenser 1.2. For the story behind it and the
reel of lenses, see [blenser: 27 Famous Lenses, One Night Shot](/rnd/blenser-ghost-reel/).

### Contents

1. [Requirements and installation](#requirements-and-installation)
2. [Quick start](#quick-start)
3. [The lens browser](#the-lens-browser)
4. [Use Lens: what it changes](#use-lens-what-it-changes)
5. [Focus and exposure](#focus-and-exposure)
6. [The Effects panel](#the-effects-panel)
7. [Ghosts & Glow](#ghosts--glow)
8. [The Lens Editor](#the-lens-editor)
9. [Render farms and sharing files](#render-farms-and-sharing-files)
10. [Preferences](#preferences)
11. [Troubleshooting](#troubleshooting)
12. [Version history](#version-history)

---

### Requirements and installation

- **Blender** 5.0 or newer; tested in 5.2 LTS.
- **Render engine:** Cycles, or Mirage, which runs the same camera shaders. EEVEE and Workbench draw a plain camera.
- **Device:** the CPU, or an NVIDIA graphics card with **OptiX**. The lenses are Open Shading Language (OSL) camera
  shaders, and Cycles runs OSL only on the CPU and on OptiX. CUDA, HIP, Metal and oneAPI cannot run them.
- **Licence:** GNU GPL, version 3 or later.

**Install.** In Blender open **Edit > Preferences > Get Extensions**, open the menu at the top right, choose
**Install from Disk…** and pick the blenser zip. Do not unzip it. To update, install the newer zip the same way; your
own lenses (see [The Lens Editor](#the-lens-editor)) live outside the add-on and survive the update.

**Optional extras.** A second zip, the extras pack, holds the lens model's source code, the lens prescriptions as
JSON, the cross-section drawings, the standalone lens editor and the build tools, for anyone who wants to study or
script them. The add-on does not need it.

---

### Quick start

1. Select your camera, press **N** in the 3D Viewport and open the **blenser** tab.
2. If a red warning shows, click **Fix**.
3. Type a lens into the search field, for example `helios`, select it and click **Use Lens**.
4. Switch the viewport to **Rendered** shading, or press **F12**.

![The blenser tab in the 3D Viewport sidebar: search, list, lens drawing and Use Lens](howto-1-pick.jpg)

---

### The lens browser

The browser appears in two places with the same contents:

- **3D Viewport > Sidebar (N) > blenser tab.** It always edits the **scene camera** and shows in every render engine.
- **Properties > Camera (Object Data) > blenser Lens.** It edits the **selected camera** and shows only when the
  render engine is Cycles or Mirage.

**Scene check.** At the top, red lines name anything that stops the lens from rendering properly:

| Warning | What **Fix** does |
|---|---|
| Custom lenses render in Cycles or Mirage only | switches the render engine to Cycles |
| Open Shading Language is off: Cycles renders a plain camera | turns on **Open Shading Language** |
| Adaptive sampling stops early on dark pixels | turns off **Adaptive Sampling**, which leaves faint ghosts and glare noisy |
| GPU rendering of OSL cameras needs OptiX | nothing; set **Preferences > System > Cycles Render Devices** to **OptiX**, or render on the CPU |

**Current lens.** When the camera already carries a blenser lens, its name, cross-section, focal length, maximum
aperture and format are shown first.

**Search.** Type any words; a lens is listed when it contains all of them. The search covers the focal length,
maker, lens name, year, patent number, format and type: `58 mm`, `zeiss 1931`, `noct`, `anamorphic`, `de401630`.

**Filters.**

- **Type:** All Types, Primes (no zooms), Zooms, Anamorphic, Fisheye, Macro, Cinema, Vintage (before 1960),
  Soft Focus, Phone, Your Lenses.
- **Format:** the image format the lens was designed for.

| Format | Sensor width | Lenses |
|---|---|---|
| Full Frame | 36 mm | 833 |
| Medium Format | calibrated to 36 mm | 93 |
| Super 35 | 24.9 mm | 18 |
| APS-C | 23.5 mm | 226 |
| Micro Four Thirds | 17.3 mm | 76 |
| 1-inch | 13.2 mm | 13 |
| 2/3-inch (16 mm film, broadcast) | 8.8 mm | 18 |
| Super 8 (Super 8 and 8 mm film) | 5.79 mm | 3 |
| Phone (camera modules) | 0.8 × the module's image circle (4:3) | 15 |

- **mm ≥ / ≤:** a focal-length range. The upper field at 0 means no upper limit.
- **Sort:** Focal Length, f-Number, Year or Name.
- **Rating:** Any Rating, or only lenses with at least that many stars. Unrated lenses are hidden by this filter.
- **Match Camera:** only lenses that would show about the same picture as the camera does now. A lens passes when
  its horizontal field of view, on its own format, is within the **±** tolerance of the camera's (15 % by default),
  and its image aspect ratio is within 25 % of the render's. The line below shows the camera's reference, for
  example `40° wide · 1.78:1`. It reads the camera the panel edits: a perspective camera with its sensor fit,
  a panoramic camera, or the lens already on it. Orthographic cameras have no field of view to match.

**Zooms** are listed at one stated focal length each, written as `24–70 mm f/2.8 … (at 24.72 mm)`.

**Lens Editor** (the button with the wrench) opens the [Lens Editor](#the-lens-editor). The circular arrow beside it
reloads the library, for example after you add lenses by hand.

Below the list, the selected lens is shown with its cross-section drawing, year and patent, maker and format.

---

### Use Lens: what it changes

**Use Lens** puts the selected lens on the camera:

- The camera's **Type** becomes **Custom**, running the lens's shader (embedded in the .blend by default, see
  [Render farms](#render-farms-and-sharing-files)).
- The render engine is switched to Cycles if it was neither Cycles nor Mirage, and Open Shading Language is turned on.
- **Sensor Fit** becomes Horizontal and **Sensor Width** the lens's format width, so the picture is what the lens
  shows on the camera it was made for. Undo with Ctrl+Z, or redo the operator with **Match Sensor** off in the
  **Adjust Last Operation** panel, to keep your sensor.
- **f-Number** stays where it was, but never wider than the lens's maximum aperture. The camera's Depth of Field
  f-stop is set to match.
- **Depth of Field** is turned on, so the focus distance or focus object drive the lens.
- **Clip Start** drops to 1 mm, since the rays start at the front element.
- Your effect settings (blades, ghosts, dirt, everything in [The Effects panel](#the-effects-panel)) carry over when
  you switch from one blenser lens to another. Anamorphic de-squeeze is reset to on.

![A Helios 44 on the camera in the Rendered viewport](howto-2-viewport.jpg)

---

### Focus and exposure

- **Focus** follows the camera's **Depth of Field**: the **Focus Distance**, or the **Focus on Object**. The focus
  distance is measured along the camera's view axis. The lens moves its glass the way the real lens focuses, so the
  field of view changes slightly as you focus (see **Focus Breathing**).
- **Focus Override (m)** in the Effects panel replaces the camera's focus distance when it is above 0. It is measured
  from the sensor.
- **Exposure** in the Effects panel multiplies the brightness of the lens's image.
- **Depth of field** comes from the glass, not from Blender's DOF: the size and shape of the blur, the cat's-eye
  bokeh towards the corners and the colour fringes in front of and behind the focus are all the lens's own.

---

### The Effects panel

The **Effects** panel sits under the lens browser and holds every setting of the lens on the camera.

**Presets.** Each preset changes only the settings it names; the f-number, focus and de-squeeze stay as they are.

| Preset | What it sets |
|---|---|
| **Clean** | coated, no ghosts, starburst, glare, onion rings, dust, smudge or scratches; round aperture |
| **Vintage** | uncoated glass, ghosts 1, veiling glare 0.02, smudge 0.3, dust 0.02 |
| **Flare** | ghosts 3, starburst 0.02, 6 blades with roundness 0.2 |
| **Dirty Lens** | smudge 0.8, dust 0.05, scratches 1, dirt on the front element |
| **Onion Rings** | polishing ripples of 0.15 µm with a 0.6 mm period on every aspheric surface |

![The Effects panel with its presets, and the Ghosts & Glow panel below it](howto-3-effects.jpg)

**Aperture**

| Setting | Meaning |
|---|---|
| f-Number | the working aperture; it cannot open wider than the lens's maximum |
| Blades | number of aperture blades; 0 = a circular stop |
| Roundness | 0 = straight blades, 1 = a circle |
| Rotation | rotation of the blade polygon, in degrees |

**Focus**

| Setting | Meaning |
|---|---|
| Focus Override (m) | distance from the sensor; 0 = the camera's Depth of Field focus |
| Focus Breathing | 1 = the field of view changes with focus as on the real lens; 0 = keep the field of view of focus at infinity |

**Optics**

| Setting | Meaning |
|---|---|
| Coating | 0 = uncoated glass, 1 = single-layer magnesium fluoride coating |
| Fresnel Loss | 1 = light is lost to reflection at every glass surface |
| Dispersion | 1 = spectral rendering with colour fringes; 0 = one wavelength (the d line), no colour noise |
| Distortion | 1 = the lens's own distortion; 0 = straight lines stay straight |
| Vignetting | 1 = the corner falloff of the lens; 0 = divide it out (cat's-eye bokeh stays) |
| Ideal Thin Lens | 1 = a perfect, aberration-free lens of the same focal length, f-number and focus, to compare against |
| Exposure | a brightness multiplier |
| Desqueeze | anamorphic lenses: 1 = the de-squeezed picture (the sensor width is the de-squeezed width); 0 = the squeezed image as it lands on the sensor |

**Flare**

| Setting | Meaning |
|---|---|
| Ghosts | flare ghosts traced in the render; 1 = the physical reflectance of the surfaces, more exaggerates |
| Starburst | share of light diffracted by the blade edges into a star; needs Blades above 0 |
| Veiling Glare | scatter probability at each surface: a haze that lifts the blacks around bright lights |

Ghosts traced in the render arrive one stray sample at a time and need many samples to clean up. For clean ghosts,
use [Ghosts & Glow](#ghosts--glow) instead and leave **Ghosts** here at 0.

**Imperfections**

| Setting | Meaning |
|---|---|
| Onion Rings (µm) | amplitude of polishing ripples on the lens surfaces, which draw concentric rings in the bokeh |
| Ripple Period (mm) | distance between the ripples |
| Ripple Surface | −1 = every aspheric surface, −2 = every surface, k = surface k only |
| Dust | share of 0.8 mm cells on the element that hold an opaque particle |
| Smudge | fingerprint grease: scatter strength |
| Scratches | scratch scatter strength |
| Dirt on Rear | 0 = dirt on the front element, 1 = on the rear element |
| Dirt Seed | a different random layout of dust, smudge and scratches |
| Dirt Map | an image of your own instead of the random layout: red = grease, green = scratches, blue = dust. Dust, Smudge and Scratches then scale the three channels |
| Map Scale | width of the map as a multiple of the element's clear diameter |
| Map Rotation | rotation of the map, in degrees |

---

### Ghosts & Glow

Ghosts & Glow adds lens flare ghosts and dirt glow to a rendered frame as a post-process, free of noise. It finds the
brightest lights in the frame, traces their ghost paths through every pair of glass surfaces of the lens on the
camera (after the method of Hullin et al., SIGGRAPH 2011), and adds glow from the smudge, scratches and veiling glare
you set. It works on the linear image, before the view transform, so the lights keep their real brightness.

{{< compare before="alley-ghosts-off.jpg" after="alley-ghosts-on.jpg" alt="Headlights through a Canon RF 50 mm" labels="Clean|With ghosts" >}}

**Settings** (panel **Ghosts & Glow (Post)**, under the Effects panel):

| Setting | Meaning |
|---|---|
| Ghost Strength | 1 = the real reflectance of the lens's surfaces; more exaggerates |
| Light Threshold | pixels brighter than this (linear) count as lights that flare |
| Max Lights | how many of the brightest lights are traced; each one costs time |
| Quality | Draft: 64 × 64 rays per light. Medium: 112 × 112, up to 320 for large ghosts. Final: 160 × 160, more where the lens or Max Ghost Rays asks |
| Max Ghost Rays | large ghosts are traced again with up to this many rays across, which smooths hairy edges at up to 16 × the time; 0 = the lens's own setting |
| Ghost Blur | a Gaussian blur over the ghosts only, in pixels |
| Smudge Glow | fingerprint grease on the front element |
| Scratch Streaks | streaks from scratches |
| Veiling Glare | scatter haze |

**Three ways to run it:**

1. **Render with Ghosts & Glow** renders the current frame and adds the pass. The result appears as the image
   **blenser post** in any open Image Editor; save it from there with **Image > Save As**.
2. **Ghosts & Glow on Render** (a checkbox) adds the pass to every render you start yourself:
   - **F12:** after the render, the render window shows the image **blenser post** with the ghosts. The clean
     frame stays in **Render Result**.
   - **Render Animation (Ctrl+F12):** Blender renders every frame as a linear EXR into a temporary folder. When the
     animation is done, blenser adds the pass to each frame and writes it to your **Output** path in your output
     format, with your view transform. The status bar counts the frames. Your output settings are untouched
     afterwards.
   - **Video output** (FFmpeg) cannot be rewritten frame by frame, so with a video format only F12 stills get the
     pass. Render to an image sequence and encode afterwards.
3. **Apply to Frames** adds the pass to frames you rendered before, on this machine or on a farm. Render them as
   **OpenEXR** (linear), click **Apply to Frames** and pick their folder. blenser reads the frame number from each
   file name, sets the scene to that frame (so animated cameras, focus and lens settings match), and writes the result
   to your **Output** path in your output format. **Esc** stops it.

**Good to know**

- The pass takes seconds per frame and Blender does not respond while a frame is processed; it does between frames.
- It uses the lens, f-number, blades and focus of the **scene camera** at that frame.
- Lights outside the frame cannot flare, because the pass only sees the frame.
- During an animation render, the clean frames wait as 16-bit EXRs in your system's temporary folder until the pass
  has run: up to about 17 MB per Full HD frame.

---

### The Lens Editor

The Lens Editor is a lens designer in your web browser. Blender serves it on your own machine (127.0.0.1), so it
needs no internet connection and nothing else to install. Click **Lens Editor** in the lens browser; it opens in your
default browser.

![The lens editor in the browser: a Helios 44 with its ray trace, lens data and surface table](howto-4-editor.jpg)

**The page**

- **Lens list** on the left, with a search field. Every library lens and every lens of your own.
- **Drawing:** the cross-section with rays traced through it, updated as you type.
- **Lens data** under the drawing: focal length, back focus, f-number, exit pupil and the on-axis spot size.
- **Lens fields:** name, maximum f-number, half field of view in degrees, coating and source (patent or reference).
- **Surface table**, one row per surface from front to back:

| Column | Meaning |
|---|---|
| R | radius of curvature in mm; 0 = flat |
| d | distance to the next surface in mm |
| medium | what follows the surface: air, a catalogue glass by name, or a glass given by its n_d / V_d |
| clear | clear semi-diameter in mm: how far from the axis light may pass |
| k | conic constant of an aspheric surface |
| A4, A6, … | even aspheric coefficients |
| A3, A5, … | odd aspheric coefficients |
| stop | marks the aperture stop |

  **+** inserts a surface above a row, **×** deletes one, **+ surface** adds one at the end.

**Buttons**

| Button | What it does |
|---|---|
| New | a new, empty lens |
| Open file… | load a prescription JSON from disk |
| Save | save the lens into your own lens folder |
| Save as… | save under a new id |
| Download JSON | download the prescription |
| Scale to EFL… | scale every length so the lens gets the focal length you enter |
| Undo (Ctrl+Z) | step back |
| Build shader | compile the lens into a blenser camera shader |

**From edit to render.** **Save**, then **Build shader**. The lens appears in Blender's lens list at once, under the
type **Your Lenses**; click **Use Lens** as for any other. A library lens you saved and built appears as
*(edited)* and replaces the original in your list. The shipped library is never changed: delete your copy to get the
original back.

**Your lens folder** is the add-on's user folder in your Blender profile; its path is shown in the add-on's
preferences. It holds `prescriptions/` (your JSON files), `lenses/` (your built shaders) and `cache/`. It survives
add-on updates.

![A Cooke triplet from the 1895 patent, open in the lens editor](howto-5-editor-triplet.jpg)

---

### Render farms and sharing files

By default **Use Lens** stores the lens shader inside the .blend as a text block (`blenser_<lens>.osl`). The file then
renders anywhere Cycles runs OSL, with or without blenser installed: on another machine, on a render node, on
[SheepIt](https://www.sheepit-renderfarm.com).

- **SheepIt** runs no Python, so Ghosts & Glow cannot run there. Render the frames as OpenEXR on the farm and use
  [Apply to Frames](#ghosts--glow) on your own machine afterwards.
- The farm must render with **Open Shading Language** on, on the CPU or OptiX.
- Lenses you built in the Lens Editor travel the same way.

---

### Preferences

**Edit > Preferences > Add-ons > blenser:**

- **Embed Shaders in the .blend** (on by default). Off: the camera points to the shader file inside the add-on
  instead. Files stay smaller but render only where blenser is installed.
- **Lens Editor** opens the editor; the line beside it shows the path of your lens folder.

---

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The image looks like a plain Blender camera | Open Shading Language is off, or the engine is not Cycles or Mirage: click **Fix** |
| Wrong or plain render on the GPU | the GPU is not on OptiX: Preferences > System > Cycles Render Devices > OptiX, or render on the CPU |
| No blenser panel in Camera Properties | the render engine is EEVEE or Workbench: use the **blenser** tab in the 3D Viewport sidebar, or click **Fix** there |
| The list is empty | a filter hides everything: set Type, Format and Rating back to All, clear the search and the focal-length range, turn **Match Camera** off |
| Faint flare and glare stay noisy | turn adaptive sampling off (**Fix** does it), or use Ghosts & Glow instead of the in-render **Ghosts** |
| Ghosts & Glow adds nothing | no pixel is brighter than **Light Threshold**: lower it, or brighten the lights |
| Corners go dark on a small-format lens | the lens was made for a smaller format than the camera's sensor width: click **Use Lens** again with **Match Sensor** on |
| My edited lens does not change | click **Save**, then **Build shader**; Build uses the saved version |

---

### Version history

- **1.2.0:** Ghosts & Glow on F12 and animation renders; **Apply to Frames**; the Super 8 format.
- **1.1.0:** the Lens Editor inside the add-on; **Match Camera** and **Rating** filters; image formats measured
  from each lens's real image circle.
- **1.0.0:** the add-on, 1,295 lenses, effects, presets and Ghosts & Glow for stills.

### Credits

Glass data: refractiveindex.info (CC0). Flare method after Hullin et al., *Physically-Based Real-Time Lens Flare
Rendering*, SIGGRAPH 2011. Example scene: Hidden Alley by Poly Haven (CC0). Maker and product names identify the
patented designs only; blenser is not affiliated with or endorsed by any lens maker.
