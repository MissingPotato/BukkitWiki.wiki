# **Windows**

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
```bat
java -jar .\BuildTools.jar\ --rev 1.14.4
```
Now the build tools should be running and extracting.



# **Linux**  
  
  
Unlike windows, linux is way more developer-friendly and should be used in developement as it eliminates any *bloat* and outside variables, if you are one of the amazing people using linux here's how to get started using the linux terminal.

## Opening it up
Usually the hotkey is one of the following:
* `SUPER + T`  
* `CTRL + ALT + T`  
But if none of those help you out, you can always press your super key and look for it. No matter the distribution you should have a terminal.  
`Super Key` = `Windows Key` ( But we're on linux so we avoid names that reference the devil )  
  
  
## Browsing  
To navigate using your terminal you can use the same command as on windows `cd` (Change Directory), this command will move your current "working directory" to the chosen path, this can be relative(`cd ./directory`) to where you are or a complete path(`cd /home/YOURNAME/Servers/MinecraftTutorial/`).  
  
Unlike windows, linux is case-sensitive, so a folder called `Games` isn't the same as `games`, remember your capitalization!
  
Your home directory should be located under `/home/YOURNAME` or straight in `$HOME` or even better `~`  
Your minecraft directory is located under `/home/YOURNAME/.minecraft` or `~/.minecraft`  
  
Your server directory can be placed anywhere, I suggest for the purposes of this tutorial running: `mkdir -p ~/Servers/MinecraftTutorial`  
  
Navigating to your server folder is super easy, using the command:  
`cd ~/Servers/MinecraftTutorial` it will land you in your server's directory!  
  
#### Running all this in the terminal
![](https://github.com/MissingPotato/BukkitWiki/blob/master/Terminals/First.png)
**Click the gif bellow to download the high-res video**
[![Watch The Vid](https://github.com/MissingPotato/BukkitWiki/blob/master/Videos/out.gif?raw=true)](https://github.com/MissingPotato/BukkitWiki/blob/master/Videos/HowToSetupPaperOnLinux.mp4?raw=true)