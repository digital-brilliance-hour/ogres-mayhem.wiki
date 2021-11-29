This page will be dedicated to code that handles special fx on the game(Will add more as time goes on):

## Adding Dust

For dust to appear behind a character during a certain frame of an animation, this code should be listed above the frame in question:

```ruby
@cmd	spawnparent "pdust" -10 0 -20
```

## Dashing Animation
The forward dash animation is always placed in the "freespecial11" animation for a model.

Here's the code to dash:

Sound:
```ruby
sound	data/chars/yusuke/broly_5-22.wav
```

Code to dash forward:

```ruby
@cmd	dasher 3 0 0
```

Frames for disappearing dash:

```ruby
        delay 2
        fshadow	0
	drawmethod	scale 0.3 0.2
	drawmethod	alpha 1
	offset	179 61
	frame	data/chars/yusuke/840.gif
	offset	178 63
	frame	data/chars/yusuke/841.gif
	offset	219 65
	frame	data/chars/yusuke/842.gif
	offset	225 79
	frame	data/chars/yusuke/843.gif
	offset	222 82
	frame	data/chars/yusuke/844.gif
	offset	223 79
	frame	data/chars/yusuke/845.gif
	offset	226 80
	frame	data/chars/yusuke/846.gif
	offset	219 83
	frame	data/chars/yusuke/847.gif
	offset	209 83
	frame	data/chars/yusuke/848.gif
	@cmd	stop
	@cmd	dasher 7 0 0
	delay	7
	frame	data/chars/misc/empty.gif
	frame	data/chars/misc/empty.gif
	drawmethod	scale 1
	drawmethod	alpha 0
	@cmd	stop
```

## Creation of dodge animation
This animation called "dodge" is used to escape by dashing in up and down directions.

The "dodge" animation should look like what's in "freespecial11" with some changes. All "dasher" and "stop" commands will need to be removed. Include the sound, while also including the frames of the player that look like a dash. In the middle of those frames you would place the following code:

```ruby
	delay	2
	fshadow	0
	drawmethod	scale 0.3 0.2
	drawmethod	alpha 1
	drawmethod	rotate 90
	offset	179 61
	frame	data/chars/yusuke/840.gif
	offset	178 63
	frame	data/chars/yusuke/841.gif
	offset	219 65
	frame	data/chars/yusuke/842.gif
	offset	225 79
	frame	data/chars/yusuke/843.gif
	offset	222 82
	frame	data/chars/yusuke/844.gif
	offset	223 79
	frame	data/chars/yusuke/845.gif
	offset	226 80
	frame	data/chars/yusuke/846.gif
	offset	219 83
	frame	data/chars/yusuke/847.gif
	offset	209 83
	frame	data/chars/yusuke/848.gif
	delay	7
	frame	data/chars/misc/empty.gif
	frame	data/chars/misc/empty.gif
	drawmethod	scale 1
	drawmethod	alpha 0
	drawmethod	rotate 0
```
