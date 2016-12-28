Welcome to the Low Poly Water asset wiki!

LowPolyWater Script | '
:---|:---
Material | A low poly water material of choice.
Camera | The main camera. This is used to grab the depth texture if Shore Blend is enabled.
Size | The size of the water plane.
Scale | Change this property to get bigger or smaller triangles.
Noise | Offset the vertices with random noise.
Grid Type | **Hexagonal:** Generates an hexagonal water plane. <br> **Square:** Generates a Square water plane.

Lighting | '
:---|:---
Color | The color of the water.
Specular Gloss | Specular lighting gloss intensity.
Specular | Specular lighting power.
Specular Color | Specular lighting color.
Smoothness | The smoothness of the water surface.
Fresnel (A) | An 8-bit alpha texture approximating a fresnel lens. A default texture is provided in the Textures subfolder.
Shading | **Flat:** Pixels inside a triangle have always the same color. Lighting is calculated in the vertex shader. <br> **VertexLit:** Lighting is calculated in the vertex shader. <br> **PixelLit:** Lighting is calculated in the fragment shader. Slowest option.

Ripples | '
:---|:---
Ripples Speed | The speed of the water ripples.
Ripple Height | The amplitude of the ware ripples.

Waves | '
:---|:---
Enable Waves | **Off:** Disable waves. <br> **LowQuality:** These waves are calculated using the Noise Texture. This option is faster than HighQuality, but the texture sampling can cause flickering/jittering of the lighting. <br> **HighQuality:** Based on Trochoidal or Gerstner waves. Slowest Option. 



