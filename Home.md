Thanks for choosing DX11Metaballs.

The **only** supported render API is **DirectX 11**(for now.)

For feedback and support email ----

# QuickStart

1. Add a new **MetaballController** from the **DX11Metaballs/Prefabs** Directory
2. Add a **Metaball** as children of the **MetaballController** (**Dx11Metaballs/Prefabs/Metaball**)
3. Select a Material.  The metaball surface should now be visible.

# Using the UI

![metaballsui](https://user-images.githubusercontent.com/40238752/41426551-e21494ba-6ffb-11e8-8feb-d53f76d1c0ab.PNG)

* **IsoValue** -- This option alters the isoValue of the generated mesh. You can think of it as the 'blobbiness' value. A smaller value produces a more rigid surface where the individual Metaballs can be made out. Larger values lead to a surface where the balls will appear to 'stretch' to coalesce with each other.

* **Cell Size** -- This option determines the Cell Size used for the generated mesh. The balls are split up into cells, and the **marching cubes algorithm** is applied to each cell. Smaller cells produce more detailed meshes, with corresponding increased in GPU usage. A good starting cellSize is to set (x,y,z) each to 1/3 of the average ball radius.

* **Source Type** -- This option determine the source of Metaball data. _'Child Metaballs'_ selects all **Metaball** components that are children of the **MetaballController**. _'Particle System'_ extracts the particle data from a selected **ParticleSystem**.

* **Regen Schedule** -- This option determines how often the Mesh is regenerated. Select _'Every Frame'_ if the metaball source data changes every frame. Choose _'Every Frame If Fixed Update'_ if the metaballs are transformed by physics or only updated in **FixedUpdate()** callbacks. 



