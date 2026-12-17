# Public CraftCAD projects

This directory contains explicitly published projects. **Everything here is public**, including names, descriptions, block source and project files. Do not publish personal information, secrets or private models. Deleting a file does not erase Git history.

Each published project has a unique directory containing:

- project.craftcad — complete versioned project and editor settings
- code.json — Blockly workspace source
- metadata.json — public gallery metadata

CraftCAD's Discover dialog reads the metadata files without authentication. Publishing requires an authenticated user with write access to enti14/CraftCAD and explicit confirmation. No shared token is embedded. The application stores a supplied token only in memory. Local autosave and private file download do not publish anything.

Gallery projects open as local copies. The application does not execute uploaded JavaScript.
