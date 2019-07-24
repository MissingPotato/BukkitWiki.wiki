# Commands
### Video Guide: [Part One](https://www.youtube.com/watch?v=k0TOCzINHV8&list=PLfu_Bpi_zcDNEKmR82hnbv9UxQ16nUBF7) & [Part Two](https://www.youtube.com/watch?v=QDto-emBf9Y&list=PLfu_Bpi_zcDNEKmR82hnbv9UxQ16nUBF7)
Commands are the fundamental basis for which plugins typically work. They are a slash followed by a segment of text that upon entering into the chat execute some code. 
> Ex: /murder Illuminatiiiiii

There are two methods to creating commands, distinguished upon the location of the command's code. The first is the command "executor" being within the main plugin class, and the second being within a separate class. Let's explore creating commands below. 


# Creating Commands
We will start by creating the executor for the command which is in other words the block of code that will run when the command is executed.

## In the Main Plugin Class

The command can be represented with the onCommand method. This will go after the onEnable and onDisable methods. 



### Add some code inside

All your files and folders are presented as a tree in the file explorer. You can switch from one to another by clicking a file in the tree.