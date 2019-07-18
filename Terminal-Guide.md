## How to open
The quickest way to open a terminal is `CTRL + R` and then typing `cmd` inside, but the newer `powershell` is recommended as it adds new features and the `cmd` is becoming deprecated.

## How to navigate to a folder
In your CMD you will be able to notice the path to where you are:
![](https://github.com/MissingPotato/BukkitWiki/blob/master/powershell_TfW38DpQUM.png?raw=true)

To navigate to a location you want to use `cd` (Change Directory), in this case to navigate to my desktop which is in `D:\Desktop\` I will have to change drives, and also move to the folder.   
To switch drives you run `DRIVER-LETTER:` in this case `D:`    
To switch to the `Desktop` folder which is inside of `D:` I will use `cd Desktop`, the terminal supports tab auto-completion.  
![](https://github.com/MissingPotato/BukkitWiki/blob/master/powershell_0sTZarVrY8.png?raw=true)
  
Side Notes:   
Using `.\` references the current directory you are in, thus the `.\Desktop\` is the same as `Desktop`  
Using `\` refers to the root of the **CURRENT** drive, so if **I** wanted to go straight to my Desktop from another location I could just use `D:\Desktop\`

## Running commands inside the terminal
Running commands is simple, for example to open up your explorer you can use `explorer .\` and it will open up in the folder that you are in currently with your terminal. Since we ran the `explorer` command and gave it the parameter `.\` ( current directory ).  
  
## Running build-tools commands in here
This is most likely why you are here, to run the build-tools command, just like the example from above we run a command with some parameters, in this case the `java` command, which will require a `.jar` to execute, in our case the `build-tools.jar`.  
Let's get to actually running it, the java command has many arguments and it uses these in a specific way `-parameter value`, so in our case it would be:  
```batch
java -jar .\BuildTools.jar\ --rev 1.14.3
```
Now the build tools should be running and extracting.










