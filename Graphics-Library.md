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