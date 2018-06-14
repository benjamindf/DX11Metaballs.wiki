Thanks for choosing DX11Metaballs.

The **only** supported render API is **DirectX 11**(for now.)

For feedback and support email ----

# QuickStart

1. Add a new **MetaballController** from the **DX11Metaballs/Prefabs** Directory
2. Add a **Metaball** as children of the **MetaballController** (**Dx11Metaballs/Prefabs/Metaball**)
3. Select a Material.  The metaball surface should now be visible.

# Using the UI

![metaballsui](https://user-images.githubusercontent.com/40238752/41408882-32295808-6fcc-11e8-89d6-9e6818428063.PNG)

The UI for the **MetaballController** is split into 3 sections
* Source - Choose between Child Metaballs (selects all **Metaball** which are children of the **MetaballController**) and Referencing a **ParticleSystem***.
* Generator - Several options for choosing how the Metaball surface is produced. More Information in the Generator options section below.
* Renderer - Choose a material for the metaball Surface.
