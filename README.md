# Archora

## About
Archora is a customizable WebGL-based 3D interior designing tool with a 2D floor planner, built on three.js. It allows users to design an interior space such as a home, apartment, or office building — including support for multi-storey office buildings.

## Features
- 2D floor planner to design your layout
- Add and place items/furniture in rooms
- Full 3D visualization and design mode
- Multi-floor support
- Preset templates
- Onboarding hints for new users

## Developing and Running Locally
To get started, clone the repository and ensure you have npm >= 3 and rollup installed, then run:

```
npm install
rollup -c
```

Rollup will only run if you have enabled command execution. If not, run the following command first:

```bash
// Windows 10
Get-ExecutionPolicy -List
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

The latter command generates `build/js/bp3djs.js` from `src`.

```
NODE_ENV=production rollup -c
```

The above command will generate `build/js/bp3djs.min.js`, a minified and uglified version of the js.

The easiest way to run locally is by:

```
rollup -c -w
```

Then, visit `http://localhost:10001` in your browser.

## Directory Structure

### `src/` Directory
The `src` directory contains the core of the project. Here is a description of the various sub-directories:

- `core` - Basic utilities such as logging and generic functions
- `floorplanner` - 2D view/controller for editing the floorplan
- `items` - Various types of items that can go in rooms
- `model` - Data model representing both the 2D floorplan and all of the items in it
- `three` - 3D view/controller for viewing and modifying item placement
