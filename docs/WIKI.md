# WebGL Flowers - Technical Wiki 📖

Welcome to the technical documentation for the WebGL Flowers project. This guide explains the inner workings of the application, including the shader logic and JavaScript implementation.

## 🏗️ Architecture Overview

The application consists of three main components:
1.  **`index.html`**: Contains the DOM structure and the GLSL shader code embedded in `<script>` tags.
2.  **`main.js`**: Handles the Three.js scene setup, render loop, and user input.
3.  **`main.css`**: Styles the UI elements and background.

## 🎨 Shader Logic (GLSL)

The core visual magic happens in the Fragment Shader (`#fragmentShader` in `index.html`).

### Noise Functions
We use `mod289`, `permute`, and `snoise` (Simplex Noise) to generate organic randomness. This ensures that stems and petals have natural irregularities.

### Flower Generation (`get_flower_shape`)
The flower shape is calculated using polar coordinates:
*   **Sectoral Shape:** `pow(abs(sin(a * _pet_n)), .4) + .25` defines the petals based on the angle.
*   **Radial Shape:** Defines the falloff from the center.
*   **Growth Animation:** The `u_stop_time` uniform is used to animate the flower growing from size 0 to full size.

### Stem Generation (`get_stem_shape`)
Stems are drawn as vertical lines that bend slightly based on noise. They also grow upwards over time.

## 💻 JavaScript Implementation (`main.js`)

### Scene Setup
We use two `THREE.Scene` instances:
1.  **`sceneBasic`**: For standard rendering.
2.  **`sceneShader`**: Contains the plane with our custom shader material.

### Double Buffering
We use two `WebGLRenderTarget` objects (`renderTargets[0]` and `renderTargets[1]`) to create a persistence effect. The output of the previous frame is fed back into the shader as a texture (`u_texture`). This allows flowers to remain on screen while new ones are drawn on top.

### Uniforms
Key uniforms passed to the shader:
*   `u_cursor`: Mouse/Touch position.
*   `u_stop_time`: Time since the last click (controls animation).
*   `u_stop_randomizer`: Random values for color and shape variation.
*   `u_flower_size_scale`: Scales flowers based on screen width (Mobile optimization).

## 📱 Mobile Optimization

The application detects screen width. If `window.innerWidth < 640`, the `u_flower_size_scale` uniform is set to `0.5`, generating smaller flowers suitable for mobile screens.

## 🎨 Customization

### Changing Colors
In the Fragment Shader, look for:
```glsl
vec3 flower_color = vec3(
    0.5 + 0.5 * cos(hue),
    0.5 + 0.5 * cos(hue + 2.094),
    0.5 + 0.5 * cos(hue + 4.189)
);
```
Modify these cosine functions to change the color palette.

### Changing Flower Size
Adjust the `flower_size_range` vector in the shader or modify the `u_flower_size_scale` logic in `main.js`.
