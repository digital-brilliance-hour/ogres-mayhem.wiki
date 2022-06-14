For each freespecial animation(except for "freespecial11"), we need the following the commands. You can put these commands starting at line 1 in the code, underneath the "anim" command:

*1.* We first need to determine if they're at the proper level to perform the move. We check to see if the model is at a certain level first and foremost. This function checks to see if you're at least at a certain power level, if you are below the level, then the animation won't run and it will play the "spawn" animation. Here's the code, "@cmd isavailable num", where "num" is the power level number you're checking for. 

Example: If I want to check that the model at least has a power level of 2, the the code will look like this:

```@cmd isavailable 2```

If I want to check to see if the model at least has a power level of 7, the the code will look like this:

```@cmd isavailable 7```

So whatever level you're checking for is the parameter for the "isavailable" function. 

[Here's a breakdown of the animation/power level relationship. Click here to view.](https://github.com/digital-brilliance-hour/ogres-mayhem/wiki/Development-Move-List-for-character)

*2.* Next we want to make sure that these specials use MP and also determine how much. First, let's make sure that the energy used is mponly with this code:

```mponly 1```

We also have to make sure we determine how much MP we use for each animation. 

[Here's a breakdown of the animation/MP Drain relationship. Click here to view.](https://github.com/digital-brilliance-hour/ogres-mayhem/wiki/Development-Move-List-for-character)

Action Moves only use a bit of MP(10, 20, and 30MP). So for action moves you would use the command "@cmd mpcost num", where _num_ equals the amount of MP to use. 

Example: If you want the special move to use up 10 MP, then you would put a 10 in place of the _num_, where the code looks like this:

```@cmd mpcost 10```

If you want the special move to use 20 MP, then the code would look like this:

```@cmd mpcost 20```

.etc. 

This code can be placed either above or below the _mponly_ line of code. 

Power Moves drain all of your MP, so for these animations, you would use the following code instead:

```ruby
@cmd changeentityproperty getlocalvar("self") "mp" 0
```

This code takes the current model being used and drains all the MP by setting it to 0. 

*3.* Let's say you want to pause all the other entities on the screen for dramatic flair. Like the charge up of Goku's Kamehameha. You would use the command "@cmd pause_all 1 num", where _num_ is the number of milliseconds you want the screen paused for. This will involve a little math and tweaking on your part when using this.

Example: Let's say you feel like the charge for the models beam takes 10 milliseconds to charge before firing, and you don't want the enemies moving around to possibly evade the beam, then you would put 10 in place of the _num_ where the code would look like this:

```@cmd pause_all 1 10```

You would place this code before the frame that starts the charge in the animation. Here is where playing around with the number comes to play. If the enemies start moving before the charge is finished, then you would increase 10 to a higher number, or if longer you would decrease. Keep tweaking until it fits just right. 

*4.* Let's say you want to zoom into your character to add flair to the move. You can zoom in and also slowmotion the screen, then zoom out and speed up the time to normal. 

Here's the code you would use to zoom in:

```ruby
@cmd	spawnbind "zoomin" 0 0 0
```

Here's the code you would use to zoom out:

```ruby
@cmd	spawnbind "zoomout" 0 0 0
```

You would place this code above the code of the frame you want to trigger it at. 

Here's the code to start slowmotion:

```ruby
@cmd	changeopenborvariant "slowmotion" 1
```

Here's the code to end slowmotion:

```ruby
@cmd	changeopenborvariant "slowmotion" 0
```

You also place this code above the code of the frame you want it triggered at.

These are the main 4 points to use building out how you want the action and power moves to be played out, and how to tie them to your power levels. 
