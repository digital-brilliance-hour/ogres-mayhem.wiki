Here are two models that you need to create a transformation. 

* 1 model of player type: this is your regular player model
* 1 model of none type: this is your transformed version of the player

Both models must use the loading method of "load" in models.txt

In the player model character details area the following code must be included:

```ruby
weapons {noneModelName} {currentModelName}
weaploss 3
```

Where the "noneModelName" will represent the name of the "none" mode, or transformed model. "currentModelName" is the name of the player model. 

For example, Naruto's player model is named "Naruto", and his transformation model, which is a "none" type, is named "kyuubiNaruto". So in the player model character details, the code would look like this:

```ruby
weapons kyuubiNaruto Naruto
weaploss 3
```

This is how you would use this code. 

On the transformation mode, or model with the type set to "none", you would add the following code to the Character Details area:

```ruby
weaploss 3
modelflag 3
```

This ensures that you won't lose this transformation unless you die end the stage. You also want to use the new, upgraded moves that have been declared in this model instead of the old ones. 

In order to transform you would go the player model, and animation that has the transformation, which should be "freespecial4", and add the following command above the first frame:

```ruby
weaponframe {framenum} 1
```
{framenum} represent the frame of the animation you want the transformation to switch at. So if you had 22 frames in an animation, and you wanted the switch to happen on the last frame, the frame number would be 21. Because frame numbers start with 0 instead of one. 

For example, there are 10 frames in an animation, and you want to switch to the new model on the frame count of 10. The code would look like this:

```ruby
weaponframe 9 1
```

If you wanted to switch at the frame count of 4, then the frame number would be 3:

```ruby
weaponframe 3 1
```

This should be all you need to code the connection between the two models and perform a transformation. 