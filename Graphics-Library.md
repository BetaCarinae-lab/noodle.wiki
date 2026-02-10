# GRAPHICS LIBRARY
Noodle has a graphics library, (as of 1.12.21+), To use it add `'graphics'` to the `needs` field in your  
`ndconf.json`, *Oh what*, You don't know how to do that?, Well its in the getting started section,  
go look at it :)  

Anyway, To initialize a basic window we use:
```
<INIT_WINDOW#(w, h, name)>
#( eg )
<INIT_WINDOW#(400, 400, "snake")>
```

To close said window use `<CLOSE_WINDOW#()>`

## Game Loop
`<WINDOW_SHOULD_CLOSE#()>` returns a boolean representing if the window is closing
so by making a basic `while` loop:
```
while(!<WINDOW_SHOULD_CLOSE#()>) {
  #( do things )
}
```
You can make a basic game loop

## Drawing
Every loop needs a `<BEGIN_DRAWING#()>` and a `<STOP_DRAWING#()>`
```
<INIT_WINDOW#(400, 400, "raylib")>

while(!<WINDOW_SHOULD_CLOSE#()>) {
 <BEGIN_DRAWING#()>
 #( do things )
 <STOP_DRAWING#()>
}

<CLOSE_WINDOW#()>
```

### RECTANGLE
`<RECTANGLE#(x: number, y: number, w: number, h: number, r: number[0-255], g: number[0-255], b: number[0-255], a: number[0-255])>`
For example this:  
`<RECTANGLE#(10, 10, 20, 20, 255, 255, 255, 255)>`
would create a white rectangle from 10, 10, to 30, 30

#### TEXT
`<TEXT#(text: string, x: number, y: number, size: number, r: number[0-255], g: number[0-255], b: number[0-255], a: number[0-255])>`  
For example this:  
`<TEXT#("text", 0, 0, 20, 255, 255, 255, 255)>`  
would create text saying `"text"` at 0, 0 with a size of 20  
  
#### CLEAR_BACKGROUND  
`<CLEAR_BACKGROUND#(r: number, g: number, b: number, a: number)>`  
Clears background, pretty self explanatory  

## Input
This is how to get user input :)

#### GET_MOUSE
`<GET_MOUSE#()>`
returns an object that has an x and a y field
```
object m_coords is <GET_MOUSE#()>
writeLn(<m_coords.x>)
```
#### IS_KEY_DOWN
`<IS_KEY_DOWN#(keycode: string)>`  
Detects if a key is down, eg  
`<IS_KEY_DOWN#("SPACE")>`  
The name of the key is in all caps  

#### RIGHT/LEFT MOUSE
`<RIGHT_MOUSE#()>` returns a bool if right mouse button is down
`<LEFT_MOUSE#()>` returns a bool if left mouse button is down

#### DELTA
`<DELTA#()>` returns a number of the amount of ms elapsed since last frame
