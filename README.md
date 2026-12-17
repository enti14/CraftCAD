# CraftCAD

An independent browser-based block CAD editor using Blockly, Three.js and JSCAD.

## Run
Serve the repository over HTTP (for example, python3 -m http.server 8000), or enable GitHub Pages from main / root in repository Settings → Pages. Internet access is required for CDN dependencies.

## Implemented in the prototype
- 19 custom CAD blocks: primitives, transforms, extrusions, CSG, colors and repetition.
- Numeric expressions, orbit camera, grid and automatic preview.
- Versioned .craftcad JSON projects, local autosave, STL and OBJ exports.
- GitHub Contents API project save/load with commit history.

## Cloud
Use a separate private project repository for nonpublic models. Use narrowly scoped authorization with Contents permissions for that repository only. The prototype keeps the token in memory, not local storage, and never commits it. No shared application credentials are included. Dependencies are externally loaded; review them before providing credentials.

## Limitations
Prototype, not full BlocksCAD parity. Variables, modules, conditional logic, text, XML import, OpenSCAD export, GLB and advanced operations are not yet implemented. Browser rendering and API behavior need integration testing. GitHub Pages must be enabled separately. The preview extrudes 2D shapes by 0.05 units for visibility.

## License
Original CraftCAD code is licensed under MIT; dependencies retain their respective licenses. No original BlocksCAD implementation code is bundled.

Reference: https://www.blockscad3d.com/editor/docs/index.html
