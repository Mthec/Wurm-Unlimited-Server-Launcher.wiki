In order for a mod to make use of the server launcher features it has to implement the right methods.  All mods must [implement WurmMod and have a .properties file from ago's modlauncher](https://github.com/ago1024/WurmServerModLauncher/wiki/Documentation).

## Interfaces

### [[WurmArgsMod]]
For getting command line arguments passed to the launcher.
### [[WurmLoadDumpMod]]
For making use of the per database `server_settings.properties` file.  Useful for server admins who don't have access to a GUI.
### [[WurmUIMod]]
For adding visual elements to the launcher.

## Layout

If you want to use a program to help you construct your UI elements, or if you have a more complex layout, then you should look into using `FXML`.

### [[FXML]]

***

That should all hopefully be enough to get you started.
Here are some examples I used for testing, you may find it useful to look at how they work, although they're what I based the above examples on.

If you need any more information on JavaFX or FXML there are a good amount of tutorials and code snippets about.  I've only just started learning about them for this project, but if you want to ask any questions feel free to ask them in the [thread on the Wurm forums](http://forum.wurmonline.com/index.php?/topic/134031-wipproposal-community-server-launcher-with-mod-support/) and I shall try to answer them.