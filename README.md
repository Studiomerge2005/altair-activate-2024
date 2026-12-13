<h1 align="center">Altair Activate 2024 - Mixed-Signal System Simulation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=555" alt="Release v1.0"></p>
​
<p align="center"><i>Altair Activate 2024 - system simulation, block diagrams, mechatronics modeling, mixed-signal design</i></p>

<p align="center"><img src="./assets/cover.png" alt="Altair Activate 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://studiomerge2005.github.io/altair-activate-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Altair Activate 2024 is a block-diagram simulation environment for modeling mixed-signal mechatronic systems in one canvas.
* On day one you drag actuator, sensor, and controller blocks onto the diagram and wire them together.
* Press Start and the solver runs your model, streaming scope plots and logged signals in the plot window.

## First 3 clicks

1. Click File > New > Model to open a blank block diagram with the block library docked on the left.
2. Drag an actuator block and a controller block from the library, then drag from the output port to the input port to connect them.
3. Click the Run button (green triangle) on the simulation toolbar to start the solve and watch the scope trace update.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New model |
| Ctrl+O | Open model file |
| Ctrl+S | Save model |
| Ctrl+Z | Undo last edit |
| Ctrl+Y | Redo edit |
| Ctrl+C | Copy selected blocks |
| Ctrl+V | Paste blocks |
| Delete | Delete selected blocks |
| F5 | Start simulation |
| Shift+F5 | Stop simulation |

## Next steps

* **Block library tour** - Browse the actuator, sensor, and signal-source palettes to see what ships in the box.
* **Solver settings** - Open Simulation > Solver Settings and try a fixed-step solver before switching to variable-step.
* **Scope and logging** - Add a scope block to a signal and export the logged data to CSV for offline analysis.

## FAQ

### How do I connect two blocks in a diagram?
Hover over an output port until the cursor changes, then drag a wire to the matching input port; release to snap the connection.

### Why does my simulation stop with a solver error?
Open Simulation > Solver Settings and reduce the step size or switch to a stiff solver; large discontinuous blocks often need a smaller step.

### Can I mix signal domains in one model?
Yes, the diagram supports electrical, mechanical, and control blocks side by side, and the solver handles the coupling automatically.

## Notes

Altair Activate is a trademark of Altair Engineering, Inc. Windows is a trademark of Microsoft Corporation. All other product names are the property of their respective owners.

<!-- m:265975ad03 -->

