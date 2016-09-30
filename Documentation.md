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

GameBoy.GPU.Screen.Data stores 'virtual' screen. It's value is RGB (Red, Blue, Green) as hex value. So it's from #000000 (0) to #FFFFFF (16777215).

For example
```C#
Screen.Data[0] = #FFFFFF; // location x=0, y=0, Color.White
// ... 

// Width = 160, Height = 140
// Use mod!
// 6000 / 160 (width) = 37.5 => 37 (index 37-1=36)
// 6000 = 160 * 37 + 80
Screen.Data[6000] = #00FF00 // location, x=36, y=80. Color=Blue
```

### First sketch of colors

Integer values for colors. 
We are using struct System.Drawing.Color (from assembly System.Drawing) 

| Color  | Value | ARGB value |
| ------ | ----- | ---------- |
| White  | 0     | #FFFFFFFF  |
| Silver | 1     | #DDC0C0C0  |
| Gray   | 2     | #FF808080  |
| Black  | 3     | #FF000000  |