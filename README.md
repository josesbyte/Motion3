# 🎵 Cinematic Particle Audio Visualizer

A stunning, browser-based **3D audio visualizer** built with **Three.js** and the **Web Audio API**. Upload any audio file and watch 150,000 neon particles dance in real-time to the beat, driven by custom GLSL shaders.

---

## ✨ Features

- **150,000 Particle System** — A massive GPU-rendered particle field for cinematic visuals
- **Real-Time Audio Analysis** — Uses the Web Audio API to extract frequency data from your music
- **3-Band Frequency Mapping:**
  - 🔵 **Bass (20–150 Hz)** → Large slow waves & camera zoom pulses
  - 🟣 **Mids (150–2000 Hz)** → Organic flowing ripples via Simplex noise
  - ⚪ **Highs (2000–16000 Hz)** → Sharp sparks and rapid particle jitter
- **Custom GLSL Shaders** — Vertex & fragment shaders for per-particle movement, sizing, and neon glow
- **Dynamic Color Palette** — Particles shift from **Electric Cyan** (low energy) to **Neon Purple** (high energy) based on height and frequency
- **Cinematic Camera** — Automatic orbital drift with bass-reactive zoom
- **Additive Blending** — Particles blend with a laser/neon aesthetic
- **Depth Fog** — Exponential fog gives the scene depth and atmosphere
- **Smooth Interpolation** — Frequency values are lerp'd to avoid jarring jumps

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge) with WebGL support
- No installation or build step required — it's a single `.html` file

### Usage

1. **Open** `ai_studio_code (17).html` in your browser (just double-click it)
2. **Click** anywhere on the screen when the overlay appears
3. **Select** any audio file (MP3, WAV, OGG, etc.) from your device
4. **Enjoy** the real-time 3D particle visualization!

---

## 🏗️ Architecture

```
ai_studio_code (17).html
├── HTML Structure
│   ├── #overlay          — Click-to-start UI layer
│   └── #fileInput        — Hidden file input (audio picker)
│
├── GLSL Shaders (embedded)
│   ├── Vertex Shader     — Particle position, size, and color computation
│   │   ├── Simplex Noise — Organic fluid movement for mid frequencies
│   │   ├── Bass waves    — Sinusoidal Y-displacement
│   │   └── High flicker  — Fast x/z jitter for sparks
│   └── Fragment Shader   — Circular soft-glow particle rendering
│
└── JavaScript
    ├── setupAudio()      — Web Audio API context, analyser, file streaming
    ├── init()            — Three.js scene, camera, renderer initialization
    ├── createParticles() — BufferGeometry with 150k particles + custom attributes
    ├── getFrequencyRangeValue() — Maps FFT data to normalized 0.0–1.0 band values
    └── animate()         — RAF loop: audio analysis → shader uniforms → render
```

---

## 🎛️ Technical Details

| Property | Value |
|---|---|
| Renderer | Three.js r128 (WebGL) |
| Particle Count | 150,000 |
| FFT Size | 2048 bins |
| Blending | `THREE.AdditiveBlending` |
| Shading | Custom GLSL (ShaderMaterial) |
| Audio API | `Web Audio API` (`AnalyserNode`) |
| Camera | PerspectiveCamera, FOV 75° |
| Noise | 3D Simplex Noise (GLSL inline) |

### Shader Uniforms

| Uniform | Type | Description |
|---|---|---|
| `uTime` | `float` | Elapsed time in seconds (drives animation) |
| `uBass` | `float` | Normalized bass energy (0.0 – 1.0) |
| `uMid` | `float` | Normalized mid energy (0.0 – 1.0) |
| `uHigh` | `float` | Normalized high-freq energy (0.0 – 1.0) |

### Custom Vertex Attributes

| Attribute | Type | Description |
|---|---|---|
| `aRandom` | `float` | Per-particle random value for sparkle variation |
| `aSize` | `float` | Per-particle base point size |

---

## 📁 File Structure

```
ai_studio_code (17).html   ← Self-contained single-file app (no dependencies to install)
```

> **External CDN Dependency:** Three.js r128 is loaded from `cdnjs.cloudflare.com`. An internet connection is required on first load.

---

## 🎨 Customization

You can tweak the following constants in the JavaScript section:

```javascript
const count = 150000;   // Particle count (lower for better performance)
const spread = 400;     // Spatial spread of particle field
```

And the following in the vertex shader:

```glsl
vec3 colorLow  = vec3(0.0, 1.0, 1.0);  // Electric Cyan  — change to any RGB
vec3 colorHigh = vec3(0.8, 0.0, 1.0);  // Neon Purple    — change to any RGB

float bassMovement = ... * uBass * 30.0;  // Scale bass displacement
float midMovement  = ... * uMid  * 15.0;  // Scale mid displacement
float flicker      = ... * uHigh * 2.0;   // Scale high-freq jitter
```

---

## 🖥️ Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 80+ | ✅ Fully supported |
| Firefox 75+ | ✅ Fully supported |
| Edge 80+ | ✅ Fully supported |
| Safari 14+ | ⚠️ May require user gesture for AudioContext |
| Mobile | ⚠️ Performance depends on GPU |

---

## ⚡ Performance Tips

- Lower `count` to `50000` or `75000` if the visualizer is slow on your machine
- The pixel ratio is capped at `2` automatically for performance
- Close other GPU-intensive browser tabs for best results

---

## 📄 License

This project is a single-file creative demo. Feel free to modify, remix, and share it.

---

## 🙏 Credits

- **[Three.js](https://threejs.org/)** — 3D rendering engine
- **Web Audio API** — Native browser audio analysis
- **GLSL Simplex Noise** — Classic 3D simplex noise algorithm (Stefan Gustavson)
