## Regular Soldiers

You can use ```soldier``` as your spawn object to spawn regular soldiers


## Fire Soldiers

There are soldiers that run from the right to left that are on fire that if running into you can damage you quite a bit. You will still use the ```soldier``` model but with the following code:

```ruby
spawn soldier
@script
void main() {
     void self = getlocalvar("self");
     changeentityproperty(self, "noaicontrol", 0);
     changeentityproperty(self, "subject_to_screen", 0);
     changeentityproperty(self, "aiflag", "walking", 0);
     changeentityproperty(self, "aiflag", "idling", 0);
     changeentityproperty(self, "aiflag", "attacking", 0);
     changeentityproperty(self, "animation", openborconstant("ANI_FOLLOW1"));
}
@end_script
noatk_duration 900
coords 530 <whatever-y-value>
at <whatever-at-value>
```

The soldier will run across the screen like below:

![My Mod - 0001](https://user-images.githubusercontent.com/48660450/170604305-485aeaac-3c9c-4284-afbc-14414f11e704.png)
![My Mod - 0002](https://user-images.githubusercontent.com/48660450/170604304-b818e99d-84ae-466f-9c60-3622a28bb3be.png)
![My Mod - 0003](https://user-images.githubusercontent.com/48660450/170604343-0047f084-5793-4608-9ebe-b07acd68b129.png)


