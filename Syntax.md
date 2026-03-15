# Noodle Syntax  
## Hello World!
I find the best way to learn something new is through visual examples  
so we'll start with hello world, really simple:  
`writeLn("Hello, World!")`

writeLn is your console.log() or your printLn!()  

## Echo-er
Then, lets look at how to build a basic thing that takes the users input and echos it back:  
(Note, as of 1.3.0 query is buggy)  
```
string usrInput is query("Enter anything!: ")  
writeLn(<usrInput>)
```
and now we get to the biggest concept with noodle  
the <>, because i wrote the language in ohm i had to find a way to access variables, and writeLn(usrInput) led  
to multiple problems. so <usrInput> basically retrieves the value from the env and outputs it  
Now we do  
`noodle ./file.nd`

and it should write
`Enter Anything!: `  
then you will write a value like "Hello"  
and then it will say
`Enter Anything!:Enter Anything!:`
because query is buggy (1.3.0/1.2.0), just type the value again, it should work then.

## Indepth in variables
Variables have multiple types  
`object` or `string` or `number` or `array` or `boolean` or `fn` or `any`  
and are declared like
`[modifiers] [type] [name] is [value]`  
for example  
`persistant number bignum is 1000000000000000000000000`  
Here is a list of modifiers and what they do
| Modifier    | Description |
| ----------- | ----------- |
| `persistant`   | We'll get to that in the `bowls` section       |
| `mut` | Variables are immutable by default, this makes them mutable        |
| `static` | Makes a variables type static |

The reason we use `<[name]>` to grab a variables value is just to avoid ohm weird-ness where it can't tell  
if `[name]` is `VarGet` or `ident` (and it also just makes the language have a signature thing, like C++ and `std::cout << "Hello, World!" << std::endl;`)

## Functions
Functions are pretty easy to understand:
```noodle
fn echoInput(input: string) {
   writeLn(<input>)
}
<echoInput("Hello, World!")>
```
However, input is immutable, to make a mutable parameter
do `fn echoInput(mut input: string)`,

return is `output([any])`,
like:
`output(10)`

## Templates
Templates are like `struct` in rust. Actually, they basically are just `struct`, just without `impl`
You can declare a template like:
```noodle
template ExampleTemplate {
   prop property is number,
   method exmethod is () {
      #( do things )
   }

}

```
And you can construct a template like:
```noodle
object exobject is ExampleTemplate {
   property: 10,
}
```
And you get properties/methods like:
```
writeLn(<exobject.property>)
<exobject.exmethd()>
```

## Others

### Loops

To loop, use: 
```
loop <number of times> {
  writeLn("This will repeat for that number of times!")
}
```

Oh and yes, to loop infinitely just use `inf` as the number of times

### Try/Catch
```
try {
  #(try thing here)
} catch(<optional error var name>) {
   writeLn(<error var name>)
}
```
We don't have `finally` because i think `finally` is stupid.

### If/IfElse/Else
```
if(<condition>) {
  #(condition is true)
} else {
  #(back up)
}
#(OR)
if(<condition>) {
  #(condition is true)
} else if(<condition> {
  #(condition isn't true
  but isn't false
  )

} else {
  #(backup)
}
```

### Bools
True is `true`, `yes` or `yeah`  
(do not use the last one in anything important)  
False is `false`, `no`, or `nah`  
(same as true here, don't use `nah` in important things)  
#### Boolean Operators
| Operator    | Description |
| ----------- | ----------- |
| `<bool> && <bool>`   | Boolean And |
| `<bool> \|\| <bool>` | Boolean Or |
| `<bool> :: <bool>` | Boolean Xor |
| `!<bool>` | Boolean Not |

### Array
Arrays are declared like:  
`array [name] is [values]`  
so `array arr is [10, 20, 30`  
you can access them like:  
`<[name][index]>`  
`<arr[10]>`  