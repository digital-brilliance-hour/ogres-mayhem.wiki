Players have a specific setup. When creating the models, you need to apply the correct animationscript, and script files to point to the correct files. 

This information will be applied in the Character Details area:
```animationscript data/scripts/spawns.c
script data/scripts/playerscript.c```

This will ensure that the player has access to the custom animation functions and commands that's required.

Also include the following code to display "#P"(1P, 2P, 3P, 4P) icon above the player when spawned:

`parrow data/chars/misc/picon/1picon.gif -18 -100

parrow2 data/chars/misc/picon/2picon.gif -18 -100

parrow3 data/chars/misc/picon/3picon.gif -18 -100

parrow4 data/chars/misc/picon/4picon.gif -18 -100

makeinv 4`

They will have an invisibility of 4 milliseconds. 

To make sure your key combinations are assigned to the correct animation(if they are available):

`com  a3  freespecial

com u a3 freespecial2

com d a3 freespecial5

com a2 freespecial11

com s freespecial3

com u s freespecial6

com d s freespecial4`

Is any of those freespecial animations are available for the player model, you would assign the corresponding "com" with that animation. 

Check out the documentation for what's needed for specials. 
