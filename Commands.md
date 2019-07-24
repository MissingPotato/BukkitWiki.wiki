
# Commands
### Video Guide: [Part One](https://www.youtube.com/watch?v=k0TOCzINHV8&list=PLfu_Bpi_zcDNEKmR82hnbv9UxQ16nUBF7) & [Part Two](https://www.youtube.com/watch?v=QDto-emBf9Y&list=PLfu_Bpi_zcDNEKmR82hnbv9UxQ16nUBF7)
Commands are the fundamental basis for which plugins typically work. They are a slash followed by a segment of text that upon entering into the chat execute some code. 
> Ex: /murder Illuminatiiiiii

There are two methods to creating commands, distinguished upon the location of the command's code. The first is the command "executor" being within the main plugin class, and the second being within a separate class. Let's explore creating commands below. 


# Creating Commands
We will start by creating the executor for the command which is in other words the block of code that will run when the command is executed.

## In the Main Plugin Class

The command can be represented with the onCommand method. This will go after the onEnable and onDisable methods. 

```java
@Override

public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {

    //code in here

return true;

}
```
There are only three important arguments for this method. **Sender**, **command**, and **args**. Sender represents the person who ran the command and args will contain and words that were added after the command. With command we can get the actual command that was run. 
### Check for a specific command

Now that we have the method for commands, we need to check to see what command was run before we can do anything further. If we don't check, then this code will be run if **any** code is executed. Do this: 
```java
if(command.getName().equalsIgnoreCase("die") && sender instanceof Player){
    Player player = (Player) sender;
    player.sendMessage(ChatColor.BLACK + "DIE");
    player.setHealth(0);
}else if(command.getName().equalsIgnoreCase("die") && !(sender instanceof Player)){
    System.out.println("You need to be a player to execute this command, dummy.");
}
```
All of this code may be overwhelming if it's your first time working with the API, but I'll break it down for you. Always read code line-by-line.

 1. Check to see if the command they executed was /die and if a player executed the command
 2. If line 1 is true, we create an object of Player from the sender since we know sender is now a player, not the console. 
 3. We send the player a message in black telling them to die.
 4. We set the player's health to 0

OR

1. Check to see if the command they executed was /die and if a player **did not** execute the command
2. Output to the console letting the server know only a player can run this command

That's it! The reason we check to see if a player executed a command and not the console is because it does not make sense to kill a console. It's common practice in most plugins. 

### Add another command

```java
//Second command
//gives player some health
if(command.getName().equalsIgnoreCase("healthplease") && sender instanceof Player){

	Player player = (Player) sender;
	player.sendMessage(ChatColor.DARK_PURPLE + "There u go");
	player.setHealth(player.getHealth() + 1);
	
}else if(command.getName().equalsIgnoreCase("die") && !(sender instanceof Player)){
	System.out.println("You need to be a player to execute this command, dummy.");
}
```

Very similar to the last command, except we are giving health. 

## Register the Command 

Now that the code is created for the commands, they need to be registered so the plugin knows they exist and need to listen for them.

### Step 1: In the onEnable method

You don't need to for commands that are inside the main plugin class! <3

### Step 2: In the plugin.yml
This file will be auto generated assuming you use the Minecraft plugin for IntelliJ. It uses YAML format so spacing and syntax is important. You will get the hang of it, just be careful.

```yaml
name: SpigotSandboxProject
version: ${project.version}
main: me.illuminatiproductions.spigotsandboxproject.SpigotSandboxProject
api-version: 1.13
description: Plugin for testing and such
commands:
	die:
		description: Die fool.
		usage: /<command>
	healthplease:
		description: Get some health
		usage: /<command>
```
>If you see red, that is just space, ignore it.
Anything indented is one tab length forward. That's important to maintain. Anyhow, this is my example plugin.yml, but the commands section is important. Each command is added with a description and usage. For this to work, you can usually have *at least* the command name and description. I don't usually add the usage. After you add this, you are done! The command will be usable in game.
## In a Separate Class

This next part shows you how to create a command executor with a separate class. This method is more common because it provides your plugin with more structure. 