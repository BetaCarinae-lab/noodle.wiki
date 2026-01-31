# Bowl Language

The bowl language is really simple, its a runorder file,
for example:
```
run ./one.nd
run ./two.nd
```
(./ refers to the CWD)
So `one.nd` is run first, lets say it looks like this:  
```
number a is 10
```
and `two.nd` is run second, lets say it looks like this:  
```
writeLn(<a>)  
```  
When you do  
`noodle ./bowl.bowl`  
you get an error like:  
`Couldn't find 'a'`

## Persistence
And this is where we get to the main concept of noodle, *persistence*  
When `one.nd` is run, The interpreter declares `a` with value `10`, but when the program is over,  
It deletes anything in the ENV, This is where `persistant` comes in  
`persistant number a is 10` basically tells the cleaner upper to not delete the variables  
really simple stuff  

## Register
Instead of `run [path]`, which can override existing variables
you can use `register [path] as module (override)` or `register [path] as module` to not override

