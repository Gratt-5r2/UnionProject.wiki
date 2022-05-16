[← Gothic API](https://github.com/Gratt-5r2/UnionProject/wiki/Gothic-API)

![image](https://user-images.githubusercontent.com/55413597/161415388-e264092b-bf84-40aa-9688-d5136183a52c.png)

***

Models and visuals - is an elements of the 2D and 3D objects.
```
• zCVisual            - base visual object
  • zCDecal           - flat double-poly model with texture (wall dust, floor dirt)
  • zCLightning       ╳ not used
  • zCMesh            - static 3DS model
    • zCVisualAnimate
      • zCMorphMesh   - morphable ASC mesh for vobs
      • zCModel       - biped ASC mesh
  • zCProgMesh        ╳ not used
  • zCProgMeshProto   - morphable ASC mesh for items
    • zCMeshSoftSkin  - element of zCModel. Used in composed models.
  • zCParticleFX      - effect defined in PFX.dat scripts
    • zCUnderwaterFX  - bubble effect
  • zCPolyStrip       - procedural poly trail
    • zCBolt          - specific poly trail
  • zCFlash           - magic barrier and rain lighting effect
  • zCQuadMark        - interactive decal (blood, shadows and etc)
```