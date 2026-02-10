# Noodle Built In Functions

## Math
Basic Syntax: `<MATH#(type: string, args...)>`  
Truncate: `<MATH#("trunc", x: number)>`  
Sin: `<MATH#("sin", x: number)>`  
Cos: `<MATH#("cos", x: number)>`  
Tan: `<MATH#("tan", x: number)>`  
Imul: `<MATH#("imul", x: number, y: number)>`  
Pi: `<MATH#("pi")>`  
E: `<MATH#("e")>`   
Round: `<MATH#("round", x: number)>`  
Floor: `<MATH#("floor", x: number)>`  
Ceil: `<MATH#("ceil", x: number)>`  
Unsigned Right Shift: `<MATH#("u-rshift", x: number, y: number)>`  
Right Shift: `<MATH#("rshift", x: number, y: number)>`  

## Date
Basic Syntax: `<DATE#(type: string)>`    
Year: `<DATE#("year")>`  
Month: `<DATE#("month")>`  
Day: `<DATE#("day")>`   
Hour: `<DATE#("hour")>`  
Minute: `<DATE#("minute")>`  
Second: `<DATE#("second")>` 

## Filesystem
Read: `<FS_READ#(path: string)>`  
Write: `<FS_WRITE#(path: string, content: any)>` 

## Array Utils
Grid: `<GRID#(w: number, h: number)>`  
Push: `push(array: ident, content: any)`  
Pop: `pop(array: ident)`  

## Cnv
`<CNV#(string)>` -> `number`  
`<CNV#(number)>` -> `string`  

## Rand
`<RAND#()>` -> `number`
