<h1 align="center">Redgiant Vfx Chromatic Displacement - Lens Dispersion Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Redgiant Vfx Chromatic Displacement - chromatic aberration, spectral fringing, lens dispersion, displacement maps</i></p>

<p align="center"><img src="./assets/cover.png" alt="Redgiant Vfx Chromatic Displacement on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🚀 Windows Install Guide</h2>

<p align="center">
  <a href="https://owllogicsoft.github.io/redgiant-vfx-chromatic-displacement/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A plugin that bends pixels along displacement maps to simulate chromatic aberration and lens dispersion.
* Load a clip, paint or import a displacement map, then tune red, green and blue offsets per channel.
* Press Apply and the effect renders into the viewer with live fringing preview and displacement falloff.

## First 3 clicks

1. Click **File > Import Footage** and pick a clip, then drop the effect on it from the **Effects > Redgiant > Chromatic Displacement** menu.
2. Click the **Displacement Map** slot and choose a gradient, noise preset or grayscale image from the layer picker.
3. Press **Space** to preview, drag the **Dispersion Amount** slider, then click **Apply** to commit the render.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New composition |
| Ctrl+O | Open footage |
| Ctrl+S | Save project |
| Ctrl+Z | Undo last parameter change |
| Ctrl+Shift+Z | Redo change |
| Space | Play or pause preview |
| Shift+R | Reset dispersion sliders to default |
| M | Toggle displacement map overlay |
| B | Toggle blue channel fringing view |
| Ctrl+Enter | Apply and render effect |

## Next steps

* **Build a custom dispersion map** - open the Map Editor and paint a radial gradient to drive directional fringing.
* **Save an effect preset** - store your tuned chromatic values as a preset for reuse across shots.
* **Export a render comparison** - use the side-by-side viewer to A/B the original and displaced frames.

## FAQ

### Does Chromatic Displacement work on proxy and preview resolutions?

Yes, the plugin renders at whichever preview resolution you set in the composition, and the dispersion scales with the output size.

### Can I mask the effect to only part of the frame?

Yes, add a mask or alpha channel before the effect and enable the **Use Alpha** switch in the dispersion panel.

### Which channel drives the displacement direction?
​
The red channel holds horizontal offset, green holds vertical, and blue can be reassigned to either axis in the channel routing dropdown.

## Notes

Redgiant Vfx Chromatic Displacement is a product of Red Giant and is referenced here for identification. All trademarks belong to their respective owners. Feature availability may vary by plugin version and host application.

<!-- m:eaf8c31873 -->

