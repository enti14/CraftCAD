# CraftCAD

Open-source block-based CAD editor, with Blockly, Three.js and JSCAD.

## Launch
Enable GitHub Pages under Settings → Pages → Deploy from a branch → main → / (root). Then open https://enti14.github.io/CraftCAD/. Alternatively serve the root folder using python3 -m http.server 8000. CDN dependencies require internet access.

## Current implementation
- 23 custom CAD blocks: 3D and 2D primitives, centering, transformations, CSG, linear extrusion with twist, rotational extrusion, axis-angle rotation, offset, stroke text.
- Numeric arithmetic, trigonometry, constants, number tests, rounding, constraints, random numbers.
- Logic, conditions, counting and repetition, variables, Blockly procedure definitions/calls.
- Three.js perspective viewport, orbit, grid, wireframe, fit, example project.
- STL, OBJ, GLB export, versioned .craftcad JSON import/export, local autosave.
- GitHub Contents API save/load and commit history.

## Cloud
Use a separate private project repository for nonpublic models. The prototype uses narrowly scoped GitHub Contents permissions and keeps credentials only in memory. Do not share credentials. External dependencies should be reviewed before using the cloud feature. GitHub Pages does not itself supply login or a database.

## Known limitations
Not full BlocksCAD parity: legacy XML import, OpenSCAD export, rotate-extrude twist, additional advanced parameters, full font support and compatibility tests are outstanding. 2D geometry is displayed as a thin extrusion. Syntax checked only; browser, geometric and cloud integration testing still required. Hosting configuration requires repository admin access via the GitHub settings UI.

## References
https://www.blockscad3d.com/editor/docs/index.html

## License
MIT for original CraftCAD code, see LICENSE. Dependencies retain their respective licenses. No original BlocksCAD implementation code is bundled.
