# Prompts for a 3D-Style Website

A curated set of prompts for creating a modern, immersive 3D-style website. Organized by use case — pick the section that matches your tool (AI website/app builder, a coding agent, an image generator for assets, or raw Three.js/WebGL development).

## 1. AI Website Builder / Coding Agent Prompts

Use these with tools like Claude, v0, Bolt, Lovable, or similar AI builders.

### Full site, general purpose
```
Design and build a modern 3D-style landing page with a hero section featuring
an interactive 3D object (e.g. an abstract shape, product model, or particle
field) rendered with Three.js and react-three-fiber. Use a dark theme with
glassmorphism cards, soft neon accent gradients, and subtle depth via
parallax scrolling. The 3D object should slowly rotate on idle and respond
to mouse movement with gentle tilt/parallax. Include smooth scroll-triggered
animations (fade + slide up) for each section using Framer Motion or GSAP.
Sections: Hero, Features (3-column with 3D icons), About, Testimonials,
Call-to-action, Footer. Fully responsive, with the 3D canvas disabled or
replaced by a static image on low-power/mobile devices.
```

### Product showcase
```
Build a product showcase page with a large centered 3D model viewer
(model-viewer or Three.js + GLTFLoader) that users can drag to rotate and
pinch/scroll to zoom. Add hotspot markers on the model that open feature
callouts when clicked. Use a light studio-style background with soft
shadows beneath the model, environment reflections (HDRI lighting), and
a floating control bar (rotate, zoom reset, color/material variants).
```

### Portfolio / agency site
```
Create a 3D-style creative portfolio homepage: full-viewport WebGL
background using a shader-based gradient or flowing particle mesh that
reacts to cursor position, an oversized bold headline with a subtle
3D text extrusion effect, and a horizontally scrolling project gallery
where each card lifts and tilts (3D transform) on hover. Keep load times
fast by lazy-loading the WebGL scene after first paint.
```

### SaaS / product landing
```
Design a SaaS landing page with an isometric 3D illustration hero (dashboard
mockup floating in 3D space with layered depth), animated on scroll so
elements separate and re-converge. Use a clean light theme, rounded 3D-style
buttons with soft drop shadows, and a feature grid where icons are small
extruded 3D shapes (rendered as pre-baked images or lightweight Lottie/Three.js).
```

## 2. Three.js / react-three-fiber Development Prompts

Use these with a coding agent to scaffold real 3D scenes.

```
Scaffold a React + Vite project using @react-three/fiber and @react-three/drei.
Create a <Scene> component with: an OrbitControls-free auto-rotating
torus knot as the centerpiece, ambient + directional lighting, an
Environment preset ("city" or "sunset") for realistic reflections, and
a floor plane with a soft ContactShadows effect. Wrap the canvas in a
Suspense boundary with a loading spinner fallback.
```

```
Add scroll-driven camera animation to an existing react-three-fiber scene:
as the user scrolls the page, move and rotate the camera along a predefined
path (use @react-three/drei's ScrollControls) so different 3D objects come
into focus at different scroll sections, synced with text overlays.
```

```
Implement a GLTF model loader component that lazy-loads a compressed
.glb model (via useGLTF + DRACOLoader), displays a progress bar while
loading, and swaps material color variants via a UI control using
useGLTF.clone() to avoid mutating the cached scene.
```

```
Build a particle system background using Three.js Points and a custom
GLSL vertex/fragment shader: thousands of points drifting slowly, size-
attenuated by distance, with additive blending for a glow effect, and a
subtle mouse-repulsion force field.
```

## 3. Image / Asset Generation Prompts

Use these with an image generator (Midjourney, DALL·E, Stable Diffusion) to produce hero art, textures, or icon sets.

```
Abstract 3D render, glossy translucent glass shapes floating in dark space,
soft volumetric lighting, purple-to-cyan gradient, studio product render,
octane render, 8k, minimal, website hero background
```

```
Isometric 3D icon set, rounded soft-shade style, pastel gradient palette,
matte plastic material, consistent 45-degree lighting, transparent
background, clean vector-like render, UI icon pack for [feature names]
```

```
Futuristic 3D dashboard mockup floating in space with layered UI panels,
depth of field, soft ambient occlusion, cool blue and violet lighting,
SaaS product illustration, high detail, clean composition
```

```
Seamless low-poly terrain texture, gradient color mapping from teal to
navy, subtle triangulated facets, top-down orthographic view, for use
as a 3D background mesh
```

## 4. Interaction & Polish Prompts

```
Add cursor-reactive tilt (3D parallax) to all card components on the page:
on mousemove, rotate each card up to 8 degrees on the X/Y axis based on
cursor position relative to the card center, with a smooth spring-based
return to neutral on mouse leave. Use Framer Motion's useMotionValue and
useTransform.
```

```
Add a page-load intro animation: a 3D logo mark assembles from scattered
fragments (position + rotation tween to final resting state) over 1.2s,
then the rest of the page fades in. Skip this animation on repeat visits
using sessionStorage.
```

```
Ensure the 3D/WebGL experience degrades gracefully: detect WebGL support
and prefers-reduced-motion, and fall back to a static hero image or CSS-
only gradient animation when either is unavailable. Also pause all
Three.js render loops when the canvas scrolls out of view using an
IntersectionObserver, to save battery/CPU.
```

## Tips for Using These Prompts

- **Be specific about performance constraints** — 3D scenes are heavy; always mention target frame budget, mobile fallback, and lazy loading.
- **Pin a color/lighting mood** (e.g. "dark neon," "clean studio white," "isometric pastel") so generated assets and code stay visually consistent.
- **Iterate section by section** rather than asking for the whole site in one shot — hero, then features, then interactions tends to produce better results.
- **Specify the stack** (Three.js, react-three-fiber, model-viewer, Spline embed, or CSS 3D transforms) up front, since "3D website" can mean anything from a WebGL scene to simple `transform: perspective()` hover effects.
