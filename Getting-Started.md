# Getting Started

To get started programming in noodle,  
Get the latest release (or any release you want)
then unzip it anywhere. CD to the directory and run  
`chmod +x ./install.sh`  
then  
`./install.sh`    

then create any file with an extension of .nd or bowl  
and run using noodle filename.nd 
 
## Config  

In the latest version (1.12.21+)  
In order to access the graphics library, fs, date, math, and utils  
run `noodle init [any name]`, eg `noodle init file_test`  
It should create `ndconf.json` in the CWD,  
It should look like this:  
```json
{
  "meta": {
    "name": "file_test",
    "ver": "0.0.0"
  },
  "needs": []
}
```  
you can add libraries to the `needs: []`, 
Eg:  
`"needs": ["graphics", "date", "math", "fs", "utils"]`  
This will allow all libraries to be used  