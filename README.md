# Zork I · with mapping by JJQAD

Play the original **Zork I: The Great Underground Empire** in your browser, with a map that draws itself as you explore.

The map works like the one you would sketch on graph paper while playing. It only shows rooms you have been in, paths you have walked and things you have seen. It never reveals anything you haven't discovered yet.

**▶ Play it here:** `https://JJQAD.github.io/ZorkMapper/`

---

## Features

- **The real game.** This is Infocom's original Zork I story file (Release 119, serial 880429), run by a small Z-machine interpreter written for this project. The game text is exactly what Zork prints.
- **A map that draws itself.** Rooms appear when you enter them. Each connection is a curved line labelled at both ends with the direction you actually typed (`W` one way, `E` coming back). The two ends can disagree, because Zork's passages don't always lead back the way you came.
- **Spoiler-free by design.**
  - A room's name appears only once you have seen it. Rooms visited in the dark show as `(dark)`.
  - Items and characters are listed only after the game mentions them.
  - Rooms that look identical to a player share one box marked "(all alike)" until you tell them apart. Drop something in one and it becomes its own room on the map.
- **Items where you left them.** Items are listed inside the room where you found them. Anything you drop moves to the room you dropped it in. Items you are carrying show in brackets, like `(lamp)`, in the last room you left them. Containers are shown with their contents, like `bottle of water`.
- **Kinds of place at a glance.**
  - Rounded green boxes are outdoors.
  - Double-lined brown boxes are inside a building.
  - Plain boxes are underground.
  - Dashed blue lines mark up, down, in, out and other special moves.
  - An arrowhead means you haven't travelled back along that path yet.
- **Inventory and changes.** Side tabs show what you're carrying (lamp on or off, containers open or closed) and a log of things you've picked up, dropped, opened or switched on and off.
- **Save the map as a PDF.** One click makes a vector PDF of your current map, sharp at any zoom and ready to print.
- **Keeps your place.** Your game and map are saved in your browser after every move, so you can close the tab and come back later.

## How to play

Type commands into the box under the game text and press Enter, just as in the original:

```
open mailbox
take leaflet
read leaflet
north
```

- **History:** use ↑ / ↓ to bring back earlier commands.
- **Several commands at once:** separate them with periods, like `n. e. open window`.
- **Saving:** `save` and `restore` work as in the original, with one save slot kept in your browser. Saving again replaces the earlier save. Restoring rewinds the game but not your map, just like notes on paper.
- **Map controls:**
  - **A− / A+** change the map's text size.
  - **Find me** scrolls to your room.
  - Clicking a room shows the ways you've left it.
  - Hovering over a room highlights its lines.
- **New game** starts over and clears the map. Click it twice to confirm.

If you have never played Zork: you are standing in an open field west of a white house. Explore, collect treasures, and try not to be eaten by a grue.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: interpreter, Zork I story file, mapper and map font, in one self-contained page |
| `LICENSE-ZORK.txt` | MIT License for the Zork I source code and story file |
| `LICENSE-FONT-JetBrainsMono.txt` | SIL Open Font License for the embedded JetBrains Mono font |
| `README.md` | This file |

There is nothing to build or install, and no server code. The game runs entirely in the browser and works offline. The one exception is the first PDF export, which loads the jsPDF library from a CDN.

## How it works

- **Interpreter:** a compact Z-machine version 3 interpreter in JavaScript. It runs the original Infocom story file and pauses whenever the game asks for input.
- **Mapper:** reads where you are from the game's own state, then records only what a player could know: rooms entered, directions typed, and objects whose names appeared in the game's text. Rooms that look identical to a player are told apart only by the things you know are lying in them.
- **Layout:** each new room is placed in the direction you travelled. A light tidy-up pass then keeps connected rooms close and stops lines from running behind other rooms.
- **Drawing:** room boxes are drawn with box-drawing characters in an embedded JetBrains Mono font. Connections are SVG curves drawn behind the boxes.

## Credits and licenses

- **Zork I** was written by Tim Anderson, Marc Blank, Bruce Daniels and Dave Lebling, and published by Infocom. In November 2025 Microsoft released the source code of Zork I, II and III under the MIT License ([historicalsource/zork1](https://github.com/historicalsource/zork1), [announcement](https://opensource.microsoft.com/blog/2025/11/20/preserving-code-that-shaped-generations-zork-i-ii-and-iii-go-open-source/)). The story file used here comes from that repository. See `LICENSE-ZORK.txt`.
- **JetBrains Mono** by JetBrains is used under the SIL Open Font License 1.1. A subset is embedded in `index.html`. See `LICENSE-FONT-JetBrainsMono.txt`.
- **jsPDF** (MIT License) is loaded from a CDN only when you export a PDF.
- The interpreter, mapper and interface are by **JJQAD**.

Zork is a registered trademark of its owner. This project is a fan-made way to play the open-source release and is not affiliated with or endorsed by Microsoft or Activision.
