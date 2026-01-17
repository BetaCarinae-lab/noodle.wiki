# Noodle Syntax  
## Hello World!
I find the best way to learn something new is through visual examples  
so we'll start with hello world, really simple:  
`writeLn("Hello, World!")`

writeLn is your console.log() or your printLn!()  

## Echo-er
Then, lets look at how to build a basic thing that takes the users input and echos it back:  
(Note, as of 1.3.0 query is buggy)  
`
string usrInput is query("Enter anything!: ")  
writeLn(<usrInput>)
`  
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
because query is buggy (1.3.0/1.2.0, just type the value again, it should work then.
