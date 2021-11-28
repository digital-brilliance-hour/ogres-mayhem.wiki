This is assuming that you've created a model with the type of "none" for the projectile. Once this is done, you must go to the Character Details area and add the following command to load it inside of the model:

```ruby
load {nameofmodel}
```

Where the {nameofmodel} is the name of the projectile model. 

For example, if the name of the projectile model is "kiBlast", then the code would look like this:

```ruby
load kiBlast
```

Once this is done, you must go to the animation that launches the projectile and add this command above the frame that you want the projectile launched:

```ruby
@cmd	projectile 1 "{nameofmodel}"  {x} {z} {y} {direction} {ptype}
```

{x} is the x value in relation to model throwing the projectile, {y} is the y, and {z} is the z value. {direction} should be 1 in this case as it will go in front of you. {ptype} is 0. You can keep the rest off. 

In our case, let's say that we want our Ki Blast to release from  20, 0, 10:

```ruby
@cmd	projectile 1 "kiBlast" 20 0 10 1 0
```

This is how you throw projectiles. 