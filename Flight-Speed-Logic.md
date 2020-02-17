The velocity of flight is three dimensional and as such has several influencing factors, here I will briefly go over these combined elements.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Flight_Forward_Speed.png)

## Acceleration Curve
Flight's forward velocity, like running is controlled by a set of Acceleration timelines that primarily provide the "SpeedMultiplier" variable. When the player takes off the current forward speed continues smoothly into flight.  

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Acceleration.png)

## Low Speed Flight
As is discussed in the [flight controls](https://github.com/jcowan097/LapwingGame/wiki/Flying) dashing provides both forward speed, as well as some falling speed. However this is not the only thing that causes the player character to loose altitude. Flying at low speed can cause lapwing to fall, while flying quickly can slightly increase height. These values are dictated by the acceleration timelines. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Lift_Adjustment.png)

This is very important when taking flight from a walking speed. At this speed the Lapwing will fall quite quickly, but this can be used as a sort of double jump or glide more than flying when performing precise platforming challenges.

## High Roll Altitude loss

When the player character's roll is greater than 60 degrees relative to the world, the actor begins to fall. The exact rate of falling is dictated by far sharp the rotation is. When the player character is completely upside-down, the character falls at the fastest rate. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/FallingSpeed.png)

## Stalling.
Note that the normalized pitch of the character also influences the speed of the character. So when pitched up, the character loses speed, and when pitched down, the character gains speed. Should the character lose all of its speed in the air, it is stalled. This simply results in the characters rotating to face downward, and letting the now downward pitch cause the character to fall. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Stalling_Logic.png)
