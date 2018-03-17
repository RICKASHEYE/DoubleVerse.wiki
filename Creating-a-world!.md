To create a new world you will need to make a new reference to the `createworld` class doing

`createworld world = new createworld(Main instance, new world(new configReplacer(Main mainClass), new loadworld(Main mainClass))));`

Somehow you would need to make a reference to the main class which is situated at

`com.rickasheye.main.Main`

in this class you can do many things such as create a world and create a world with the code. and later down the track with deleting a world and things this main code will be used but not createworld it will be related to the homepage class names

`world.CreateWorld("worldname", (Player used to create the world), "NORMAL", "-g")`

this code will generate a world on execute the problem is that you cant manipulate that world in really anyway its more of a generate a world only hopefully in the future something like that will be implemented

"worldname" - this code is the name of the world!

(Player used to create the world) - is the creator of the world like say you are doing a command to create a world or a method to create world you would need to get a player instance this can be any player as their is no lockdown feature

"NORMAL" - this is the world type like what is referred in game

"-g" is the generate structures or not like villages etc... this is also used like what it is ingame with "-g" to enable and "-n" to disable it

overall the world.createworld is a variable which in return you can manipulate it like a normal world in java in spigot