The first thing you need to do is add the following script to the level:

```updatescript data/scripts/levels/stage-engine.c```

If you're unsure where, just put it under the ```stagenumber``` declaration

Next involve a lot of math to target the appropriate part of the stage. There are three things to take note of when determining this. 

* Where you want your player to stand
* Where you want the boss to stand. 
* Making sure there's at least 500 worth of background to work with

Some relationships you need to be mindful of:

* You will be spawning the boss model outside of the camera, so 530 from the ```at``` point. Because you want the boss to already be spawned and waiting by the time they're in camera view. 
* By default the camera offset for the player is in the middle of the camera, 240px. Since the camera width size is 480px. 
* In order for the player to appear on the left side of the screen when the camera moves, there's a shift of the offset to 120 instead of 240. That has to be taken into account. 

Now let's go over the following code:

```ruby
spawn empty
@script
void main() {
setglobalvar("bossInterlude", 1);
setglobalvar("bossStopX", {spot where you want the player to stop});
setglobalvar("bossStopY0", 107);
setglobalvar("bossDialog", "{name of dialog alias}"); //This is whatever the dialog alias is for the stage
}
@end_script
coords 1 1
at {left camera edge value} //(Remember this is where the code above this line will run. Where the left side of the camera will hit)
```

Where this goes is dependent on when you want to run and where you want the player to stop walking. 

Now here's the code for spawning the boss:

```ruby
spawn {name of boss model}
boss 1
@script
void main() {
     void self = getlocalvar("self");
     changeentityproperty(self, "noaicontrol", 1);
     changeentityproperty(self, "subject_to_screen", 0);
     changeentityproperty(self, "aiflag", "walking", 0);
     changeentityproperty(self, "aiflag", "idling", 0);
     changeentityproperty(self, "aiflag", "attacking", 0);
     changeentityproperty(self, "animation", openborconstant("ANI_IDLE"));
}
@end_script
alias  Sasuke
coords	530 200 //Since the spawn is happening off camera, it's being spawned 50px to the right of the camera, or offscreen
at {left camera edge value} //(Remember this is where the code above this line will run. Where the left side of the camera will hit)
```
