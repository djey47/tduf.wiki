*(from TDUF 2.0)*

This allows to display and modify paints that are assigned to different vehicle parts:
  - exterior: main color, secondary color, brake calipers
  - interior: main color, secondary color, material.

Assignment is written into TDU database, whereas material configuration lays in the common **Euro\Bnk\Vehicules\Colors.bnk>Colors.2DM** packed file

![Materials Editor](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-materials-exterior.png)

## View materials

*TODO*

## Edit colors and shader preset

- Each material can be changed via set of 3 colors (+ 1 unused color setting, untested still): ambient, diffuse, or specular. Just pick appropriate color with the palette
- Also it is possible to select a different shader configuration (at your own risk).

## Display advanced settings

Click *More...* button to access material advanced information. That are:
- Registered layers
- More shader settings
- Misc. and still unknown parameters :-)

![Materials Editor: advanced info](https://github.com/djey47/tduf/raw/master/src/wiki/tduf-database-editor-materials-advanced.png)

This information is still at read-only state for now.