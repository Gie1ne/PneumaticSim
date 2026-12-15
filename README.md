# Pneuma Sim – 3D Pneumatic Trainer Simulator

A browser-based 3D pneumatic training board built with HTML, CSS, JavaScript, and Three.js.

## Features

- Festo-style slotted aluminium training board in 3D
- Drag-and-drop components onto the board
- Move components around; connected pipes follow
- Collapsible component categories that slide open to the right in the bottom bar
- Actions separated on the left: Operate, Pipe, Move, Erase, Undo, Redo
- Compact icon-only action rail on mobile
- Dark and light mode, remembered on the device
- Help button (`?`) explaining the full app
- Reset clears all components and pipes, with Undo available
- Circuit auto-saves in the browser

## Directional valves

The Valves category shows one representative for each designation:

- 2/2 Way Valve
- 3/2 Way Valve
- 4/2 Way Valve
- 5/2 Way Valve
- 5/3 Way Valve

Double-tap / double-click a placed valve to open its configuration popup. From there you can set:

- Designation: 2/2, 3/2, 4/2, 5/2, or 5/3 Way
- Configuration: NC, NO, solenoid spring, single/double solenoid, pilot, or 5/3 center type
- Left and right actuation
- External supply options
- Description
- Reversible
- Initial position
- Dominant signal
- Standard nominal flow rate
- Mirror horizontal / vertical

Single tap a valve in Operate mode to change its spool position. The valve label shows its current internal passages.

## Numeric ISO port numbering

All ports are numbered, not lettered:

| Port | Meaning |
|---|---|
| `1` | Pressure supply |
| `2`, `4` | Working ports |
| `3`, `5` | Exhaust ports |
| `11`, `12` | Logic valve inputs |
| `12` | Pilot signal connecting supply `1` to working port `2` |
| `14` | Pilot signal connecting supply `1` to working port `4` |

The pressure gauge has two ports: `1` inlet and `2` outlet/pass-through.

## Valve logic

- **2/2 NC:** normal `1 ✕ 2`; actuated `1 → 2`
- **2/2 NO:** normal `1 → 2`; actuated `1 ✕ 2`
- **3/2 NC:** normal `2 → 3`; actuated `1 → 2`
- **3/2 NO:** normal `1 → 2`; actuated `2 → 3`
- **4/2:** normal `1 → 2`, `4 → 3`; actuated `1 → 4`, `2 → 3`
- **5/2:** normal `1 → 2`, `4 → 5`; actuated `1 → 4`, `2 → 3`
- **5/3 Closed Center:** center position closes all ports
- **5/3 Exhaust Center:** center position `2 → 3`, `4 → 5`
- **5/3 Pressure Center:** center position `1 → 2`, `1 → 4`

## How to use

1. Open a component category at the bottom.
2. Drag a component onto the training board, or tap it then tap the board.
3. Use **Pipe** mode to drag from one numbered port to another, or tap two numbered ports.
4. Use **Operate** mode to tap valves and switch air on/off.
5. Double-tap a valve to configure it.
6. Double-tap a pipe in Operate mode to delete it.
7. Drag empty space to orbit; pinch or scroll to zoom.

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `pneumo-bench`.
2. Upload all files from this zip to the repository root:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md`
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Open the GitHub Pages URL after deployment finishes.

GitHub Pages serves the app over HTTPS, so the PWA manifest and service worker can work for installation and offline use after the first load.

## Notes

- Three.js and fonts are loaded from CDNs, so the first load needs internet.
- Actuation type, mirror, dominant signal, and flow rate are saved in valve configuration; designation, subtype, and initial position affect ports/logic.
