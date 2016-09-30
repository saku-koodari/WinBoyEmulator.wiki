# Documentation
This page contains some documentation about WinBoyEmulator

## Concept
The 'big picture' of WinBoyEmulator. As you can see, the Emulator itself is still a pretty spaghetti code. I will redesign it right after video rendering works.
Idea is to keep 
 * startup program (WinBoyEmulator.Forms),
 * the emulator (WiBoyEmulator.GameBoy) and
 * rendering (WinBoyEmulator.Rendering)
as separate from each other as possible. Then you can later switch GameBoy to GameBoyAdvance easily for example, if you want to.
To keep this simple project communicate each other with factory classes (GameBoy/Emulator.cs & Rendering/Renderer.cs).
[[https://github.com/saku-kaarakainen/WinBoyEmulator/blob/sharpgraphics/documentation/concept.png]]

## GameBoy Colors
Integer values for colors. 
We are using struct System.Drawing.Color (from assembly System.Drawing) 

| Color  | Value | ARGB value |
| ------ | ----- | ---------- |
| White  | 0     | #FFFFFFFF  |
| Silver | 1     | #DDC0C0C0  |
| Gray   | 2     | #FF808080  |
| Black  | 3     | #FF000000  |