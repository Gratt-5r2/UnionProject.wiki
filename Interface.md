[← Gothic API](https://github.com/Gratt-5r2/UnionProject/wiki/Gothic-API)

![image](https://user-images.githubusercontent.com/55413597/161415768-0935ccf8-142d-4f80-b5e3-baf4bb0a0dc1.png)

***

That what can you see on the screen.
```
white       - abstract objects
light green - universal interface object with input methods
violet      - interactive interface
pink        - menu elements
dark green  - progress bar in save & load screens
mid blue    - hp, mana and stamina bars
multicolored• zCViewDraw   - drawable object
            • zCViewFX     - effect (kinescope, pulsating effect)
            • zCViewPrint  - multiline text object
            • zCViewDialog - selectable text object
yellow      - dialog boxes
dark yellow - interactive world map

```
Coordinates are split into two types:
- virtual - bounds of the interface is a `8192x8192` vt, where `4196` is a center of the screen. You can convert virtual to absolute: `int ax = view->nax(vx)` and `int ay = view->nay(vy)`.
- absolute - if you want to move or resize interface object by absolute points, you should convert it to virtual: `int vx = view->anx(ax)` and `int vy = view->any(vy)`.