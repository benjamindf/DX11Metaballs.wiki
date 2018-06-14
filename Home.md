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
* **Source** - Choose between Child Metaballs (selects all **Metaball** which are children of the **MetaballController**) and Referencing a **ParticleSystem**.
* **Generator** - Several options for choosing how the Metaball surface is produced. More Information in the **Generator options** section below.
* **Renderer** - Choose a material for the metaball Surface.

## Generator Options
* Blobbiness - Controls the isoValue of the generated surface. Smaller values produce surfaces that retain the features of individual metaballs. Large values produce surfaces where the balls have coalesced.
* Cell Size - DX11 Metaballs uses a variant of the Marching Cubes algorithm. The Cell size determines the quality of surface mesh (You can see this by viewing the scene in Wireframe Mode). Its important to find  a good Cell size as this directly impacts performance. The smaller the cell size, the slower. For large systems, a cell size where x,y,z are all about 1/3 of the ball radius is a good compromise. For smaller systems (< 100) balls, you can get away with more.
* Regen Schedule - Determines when the mesh is regenerated. Choose **EveryFrame** if you will be moving the metaballs programmatically inside an Update() callback. Choose **EveryFrameIfFixedUpdate** if the balls are moved by the physics engine or in FixedUpdate(), and choose OnDemandOnly if you only want to control the generation via script.
