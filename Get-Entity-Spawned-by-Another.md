There's now a variable that can be used to target the last spawned model or entity inside of animation. 

Use case for this is when a model spawns another, like a projectile or FX during one of their animations. 

Every time you spawn another entity using ```@cmd spawn01```, you can target that spawned entity by using ```getlocalvar("currentSpawn")```. When you spawn another entity, that variable is overwritten with the entity spawned last. Keep that in mind. 

##Change Draw Method of a Spawned Entity

You can change the method, stuff like size, direction, opacity, colors, .etc now. 

Here's an example of an animation that spawns another entity, but also scales down the size at the same time. This way you don't have to create a bunch of models with different sizes, you can set the size at will. 

```ruby
anim	run
	bbox	3 2 37 39
	delay	7
	loop	1
	offset	18 40
	frame	data/chars/Bakugou/14.gif
	offset	22 40
	@cmd	spawn01 "bAirPush" -40 0 0
	@cmd	changedrawmethod getlocalvar("currentSpawn") "enabled" 1
	@cmd	changedrawmethod getlocalvar("currentSpawn") "scalex" 96
	@cmd	changedrawmethod getlocalvar("currentSpawn") "scaley" 96
	frame	data/chars/Bakugou/15.gif
	offset	18 40
	frame	data/chars/Bakugou/14.gif
	offset	18 40
	frame	data/chars/Bakugou/14.gif
```
