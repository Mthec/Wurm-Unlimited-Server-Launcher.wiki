The new console menu system is fairly straight-forward, hopefully...  The menu will list what options are available at the current menu level, then by typing in commands you can explore the various options available.  If you should get into trouble, the global commands should be able to help you out.

## Global commands
These can be typed any time, except when a confirmation question appears.

    help
Shows you the help text for the current menu level.

    help <option>
    `help start`
Shows you the help text for a specific option.

    menu
Go to the main menu.

    up
Go up one menu level.  For example, if you type `players` followed by a user name (`Rolf`) then decide you want a different user, but don't want to have to return to the main menu, just type `up` and you will find yourself back at the `players` menu.

    list
Lists all the non-global options currently available to you.  Useful if the menu has disappeared of the screen.

## Menu
A menu is simply a level in the menu system that contains options or other menus.  Simply type the name of a listed menu to enter it.

This saves being overwhelmed by the total number of options available.

For example:

    The Main Menu
        players
            Rolf
                name
                position_x
                position_y
                power
                server
                undead
            John
                name
                ...
            ...

## Options
Options do something, what exactly depends on the option.  

#### Some options just need you to type the option itself and they will do whatever it is they are meant to do.

e.g. `start` to start the current server.

#### Some options take extra information, these are called parameters.

e.g. `shutdown` can take two optional parameters, `shutdown <time> <reason>`.

    shutdown 10 The server will shutdown in ten seconds.

The first is a number that specifies how long till the server will shutdown, and any further text will be taken as the shutdown reason that is displayed to players.

#### Some options are values that can be changed.

e.g. In the `players` menu when you select a user you can type an option and it will tell you the current value.

    name
    name is currently - Rolf

If you wish to change the value, simply type the option followed by what you want to change it too.

    name John
    name set to John

#### Some values take words, sentences, numbers or true/false.  It depends on the value.

#### Blank values

One problem that arises is if you want to set a value to nothing.  If you just type the option it will tell you the value, in order to set a value as blank you need to use `set`.
e.g. If you wish to set the Message of the Day to blank, type the following.
    motd set

If for some reason you want to set the a value to set, then just type set a second time.
    motd set set

I realise this is a bit complicated, but it shouldn't come up often.  If you can suggest a better way then please, let me know.

## Option chaining
You can "chain" some options together to save pressing enter and having the next menu appear.

For example, if you want to select a server, and you know what it's called, you can just type the following on the main menu:

    select Adventure

Because you know there will be an `Adventure` option, you don't need to wait and see the list.  You can also chain with `menu` and `up`.  So if you find yourself deep in a series of sub-menus, you can do the same as above, like this:

    menu select Adventure

There aren't many levels to the built-in menu system, however if mods implement menus there could be some quite complex structures at some point.