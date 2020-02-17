## Walking (Left Stick)
Walking in Lapwing controls mostly how you would expect it. The left stick on a gamepad moves the player character in the desired direction. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/WalkingControls.png)

The players current walking speed is 1000 unreal units scaled by the direction of the left stick input.

The rotation rate is set to 1080 while walking to allow for quick change of direction by the player. 

## Jumping (Bottom Face Button)

While walking or running when the jump button is pressed, the player character will jump off the ground using the built in "Jump" function in UE4. 
![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Jump.png) 
However due to the default jump having a 'floaty' quality I utilize a timeline. The timelines returned value will scale gravity on the character giving me a more satisfying and customizable jump arc.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Jump_Gravity.png)

On Releasing the jump button the timelines play rate is set to 3. This allows for holding the button to have a longer jump.