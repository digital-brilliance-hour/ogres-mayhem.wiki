So when developing a character, this is the format of how we create our playable characters. Otherwise the moves won't register:

Animations for models:
attack1
attack2
attack3
chargeattack - when the player presses and hold attack key for a few seconds and lets go. A really heavy kick or something similar
fall
idle
jump
pain
rise
run
runattack
walk

freespecial - a level one special attack
freespecial11 - something looking similar to a dash
freespecial2 - another mid level special attack
freespecial5 - most powerful special attack
freespecial3 - a projectile move(throwing some kind of blast)
freespecial4 - transforming animation
freespecial6 - most powerful projectile move(can be screen clearing)

The key combinations for the specials are the following:

MP is acquired by attacking enemies, items, and during levelling up of Power Level(can reach up to Level 20)
code for the power level assignments can be found in: build/Data/scripts/levelhelp.c

Action Move list:
Action: Power Level 2 - **freespecial**, Drains 10 MP
Up, Up, Action: Power Level 3 - **freespecial2**, Drains 20 MP
Down, Down, Action - Power Level 5 - **freespecial5**, Drains 30 MP

Power Move list: Drains all MP
Power: Power Level 4 - **freespecial3**
Down, Down, Power: Power Level 7 - **freespecial4**
Up, Up, Power: Power Level 6 - **freespecial6**


