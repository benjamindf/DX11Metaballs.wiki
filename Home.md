Thanks for choosing DX11Metaballs.

The **only** supported render API is **DirectX 11**(for now.)

For feedback and support email ----

# QuickStart

1. Add a new **MetaballController** from the **DX11Metaballs/Prefabs** Directory
2. Add a **Metaball** as children of the **MetaballController** (**Dx11Metaballs/Prefabs/Metaball**)
3. Select a Material.  The metaball surface should now be visible.

# Using the UI

![metaballsui](https://user-images.githubusercontent.com/40238752/41426551-e21494ba-6ffb-11e8-8feb-d53f76d1c0ab.PNG)

* IsoValue -- This option alters the isoValue of the generated mesh. You can think of it as the 'blobbiness' value. A smaller value produces a more rigid surface where the individual Metaballs can be made out. Larger values lead to a surface where the balls will appear to 'stretch' to coalesce with each other.
* Cell Size -- This option determines the Cell Size used for the generated mesh. A smaller cellSize leads to a more detailed mesh, but is more GPU-intensive (time and memory). A good starting cellSize is (x,y,z) values of 1/3 the average ball radius.
* Source Type -- This option determine the source of Metaball data. 'Child Metaballs' selects all **Metaball** components that are children of the **MetaballController**. 'Particle System' extracts the particle data from a selected **ParticleSystem**.
* Regen Schedule -- This option determines how often the Mesh is regenerated. Select 'Every Frame' if the metaball source with change every frame. Choose 'Every Frame If Fixed Update' if the metaball's are transformed by physics or only updated in FixedUpdate() callbacks. 


## Generator Options
* Blobbiness - Controls the isoValue of the generated surface. Smaller values produce surfaces that retain the features of individual metaballs. Large values produce surfaces where the balls have coalesced.
* Cell Size - DX11 Metaballs uses a variant of the Marching Cubes algorithm. The Cell size determines the quality of surface mesh (You can see this by viewing the scene in Wireframe Mode). Its important to find  a good Cell size as this directly impacts performance. The smaller the cell size, the slower. For large systems, a cell size where x,y,z are all about 1/3 of the ball radius is a good compromise. For smaller systems (< 100) balls, you can get away with more.
* Regen Schedule - Determines when the mesh is regenerated. Choose **EveryFrame** if you will be moving the metaballs programmatically inside an Update() callback. Choose **EveryFrameIfFixedUpdate** if the balls are moved by the physics engine or in FixedUpdate(), and choose OnDemandOnly if you only want to control the generation via script.
