# Machine Memory Field

<https://linobollansee.github.io/machine-memory-field/>

**Realtime Computational Cinema in WebGL2**

Machine Memory Field is a fullscreen generative artwork that uses procedural noise, domain warping, cellular synthesis, and fractal structures to create evolving visual landscapes resembling machine cognition, memory architectures, and synthetic perception.

The entire piece is rendered in a single WebGL2 fragment shader with no external dependencies.

---

## Features

* Pure WebGL2 rendering
* Single-pass fragment shader
* Procedural animation
* Randomized visual states
* Responsive fullscreen canvas
* No textures or assets required
* GPU-accelerated realtime rendering

---

## Interaction

| Action        | Effect                           |
| ------------- | -------------------------------- |
| Click         | Generates a new random seed      |
| Resize Window | Updates viewport resolution      |
| Refresh Page  | Creates a new procedural session |

---

# Architecture

The application consists of:

1. HTML canvas
2. WebGL2 context
3. Fullscreen quad renderer
4. Vertex shader
5. Fragment shader
6. Animation loop

The fragment shader performs all visual computation.

---

# Editable Parameters

The artwork is intentionally designed to expose many artistic control points.

---

## Global Animation Speed

```glsl
float t = time * 0.42 + seed * 3.0;
```

### Controls

| Value  | Purpose                 |
| ------ | ----------------------- |
| `0.42` | Master animation speed  |
| `3.0`  | Seed influence strength |

### Examples

Slower motion:

```glsl
time * 0.2
```

Faster motion:

```glsl
time * 1.0
```

---

## Camera Zoom

```glsl
float zoom = 1.5 + sin(t*0.05)*0.2;
```

### Controls

| Value  | Purpose                |
| ------ | ---------------------- |
| `1.5`  | Base zoom level        |
| `0.05` | Zoom oscillation speed |
| `0.2`  | Zoom amplitude         |

### Effects

Lower values:

```glsl
float zoom = 0.8;
```

* Wider view
* More structures visible

Higher values:

```glsl
float zoom = 3.0;
```

* Macro-detail exploration
* More abstract imagery

---

## Domain Warp Iterations

```glsl
for(int i=0;i<14;i++)
```

### Controls

| Value | Purpose               |
| ----- | --------------------- |
| `14`  | Number of warp passes |

### Effects

Low values:

```glsl
for(int i=0;i<6;i++)
```

* Simpler patterns
* Faster rendering

High values:

```glsl
for(int i=0;i<25;i++)
```

* Chaotic structures
* Dense topology
* Higher GPU cost

---

## Warp Strength

```glsl
warp += vec2(...) * 0.12;
p += warp * 0.22;
```

### Parameters

| Value  | Purpose                    |
| ------ | -------------------------- |
| `0.12` | Warp accumulation strength |
| `0.22` | Warp application strength  |

### Effects

Increase:

```glsl
0.30
```

Produces:

* Turbulence
* Fluid motion
* Fractal folding

Decrease:

```glsl
0.05
```

Produces:

* Stable geometry
* Cleaner structures

---

## Rotation Dynamics

```glsl
p *= rot(0.09*sin(fi + t*0.25));
```

### Parameters

| Value  | Purpose            |
| ------ | ------------------ |
| `0.09` | Rotation amplitude |
| `0.25` | Rotation speed     |

### Effects

Higher amplitude:

```glsl
0.30
```

Creates:

* Spirals
* Vortex structures
* Strong flow behavior

---

## FBM Layers

```glsl
for(int i=0;i<8;i++)
```

### Parameters

| Value | Purpose       |
| ----- | ------------- |
| `8`   | Noise octaves |

### Effects

Lower:

```glsl
4
```

* Smoother forms
* Better performance

Higher:

```glsl
12
```

* Rich micro-detail
* More complexity

---

## Noise Scale

```glsl
float d1 = fbm(q*1.2 + t*0.05);
float d2 = fbm(q*3.5 - d1*2.0);
float d3 = fbm(q*7.0 + d2*4.0);
```

### Parameters

| Variable | Scale |
| -------- | ----- |
| d1       | 1.2   |
| d2       | 3.5   |
| d3       | 7.0   |

### Effects

Smaller scales:

```glsl
0.5
```

Large smooth formations.

Larger scales:

```glsl
15.0
```

Fine neural textures.

---

## Flow Field Strength

```glsl
q += flow * 2.0;
```

### Parameter

```glsl
2.0
```

### Effects

Lower:

```glsl
0.5
```

Gentle distortion.

Higher:

```glsl
5.0
```

Extreme nonlinear deformation.

---

## Cellular Layers

```glsl
for(int i=0;i<7;i++)
```

### Parameter

```glsl
7
```

### Effects

Lower:

```glsl
3
```

Minimal architecture.

Higher:

```glsl
12
```

Dense computational networks.

---

## Cellular Frequency

```glsl
sin(cp.x*4.0)
cos(cp.y*4.0)
```

### Parameter

```glsl
4.0
```

### Effects

Lower:

```glsl
2.0
```

Large structures.

Higher:

```glsl
10.0
```

Micro-topologies.

---

## Fold Frequency

```glsl
sin(length(q)*26.0 - t*5.0 + d3*12.0)
```

### Parameters

| Value | Purpose          |
| ----- | ---------------- |
| 26.0  | Ring density     |
| 5.0   | Animation speed  |
| 12.0  | Noise modulation |

### Effects

Increasing ring density:

```glsl
40.0
```

Creates intricate interference patterns.

---

## Structure Threshold

```glsl
smoothstep(0.7, 1.0, cellular + folds*0.35);
```

### Parameters

| Value | Purpose           |
| ----- | ----------------- |
| 0.7   | Lower threshold   |
| 1.0   | Upper threshold   |
| 0.35  | Fold contribution |

### Effects

Lower threshold:

```glsl
smoothstep(0.4, 0.8, ...)
```

More visible structures.

Higher threshold:

```glsl
smoothstep(0.9, 1.2, ...)
```

Sparse structures.

---

## Color Palette

```glsl
palette(float t)
```

Current offsets:

```glsl
0.00
0.15
0.35
```

### Effects

Changing offsets alters the entire color identity.

Examples:

### Cyberpunk

```glsl
0.00
0.33
0.66
```

### Oceanic

```glsl
0.10
0.20
0.50
```

### Monochrome

```glsl
0.00
0.00
0.00
```

---

## Vein Structures

```glsl
float veins =
abs(
  sin(q.x*20.0)
  *
  sin(q.y*20.0)
);
```

### Parameters

| Value | Purpose            |
| ----- | ------------------ |
| 20.0  | Vein frequency     |
| 28.0  | Sharpness exponent |

### Effects

Lower frequency:

```glsl
8.0
```

Large biological structures.

Higher frequency:

```glsl
50.0
```

Neural circuitry appearance.

---

## Center Vignette

```glsl
float centerBias =
exp(-length(uv)*2.8);
```

### Parameter

```glsl
2.8
```

Controls center emphasis.

---

## Film Grain

```glsl
float grain =
hash(gl_FragCoord.xy + t)
*
0.04;
```

### Parameter

```glsl
0.04
```

### Effects

| Value | Result       |
| ----- | ------------ |
| 0.00  | Clean image  |
| 0.02  | Subtle grain |
| 0.08  | Film texture |
| 0.15  | Heavy noise  |

---

## Gamma / Contrast

```glsl
col = pow(col, vec3(1.15));
```

### Effects

| Value | Result                  |
| ----- | ----------------------- |
| 0.8   | Brighter                |
| 1.0   | Neutral                 |
| 1.15  | Current                 |
| 1.5   | Darker, richer contrast |

---

# Creative Presets

## Neural Network

```glsl
Warp Iterations: 20
Flow Strength: 4.0
Vein Frequency: 40.0
Grain: 0.02
```

## Alien Ocean

```glsl
Zoom: 0.8
Cellular Frequency: 2.0
Flow Strength: 1.0
```

## Machine Cathedral

```glsl
Cellular Layers: 12
Threshold: 0.9
Rotation Amplitude: 0.18
```

## Cosmic Memory

```glsl
Zoom: 2.5
Fold Density: 40.0
Palette Offsets:
0.00
0.33
0.66
```

---

# Performance Tuning

For slower GPUs:

```glsl
FBM Octaves: 4
Warp Iterations: 6
Cellular Layers: 4
```

For high-end GPUs:

```glsl
FBM Octaves: 12
Warp Iterations: 25
Cellular Layers: 12
```

---

# License

Copyright (c) 2026 Lino Bollansee
