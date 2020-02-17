## Walking (Left Stick)
Walking in Lapwing controls mostly how you would expect it. The left stick on a gamepad moves the player character in the desired direction. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/WalkingControls.png)

The players current walking speed is 1000 unreal units scaled by the direction of the left stick input.

The rotation rate is set to 1080 while walking to allow for quick change of direction by the player. 


## Jumping (Bottom Face Button)

While walking or running when the jump button is pressed, the player character will jump off the ground using the built in "Jump" function in UE4. 
![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Jump.png) 

However due to the default jump having a 'floaty' quality I utilize a timeline. The timelines returned value will scale gravity on the character giving a more satisfying and customizable jump arc.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Jump_Gravity.png)

On Releasing the jump button the timelines play rate is set to 3. This allows for holding the button to have a longer jump.


## Accelerate (Right Trigger) and Decelerate (Left Trigger)

When the player pulls the right trigger, and is on the ground, the player character begins to accelerate and in considered 'Running". Forward velocity is controlled by the acceleration timelines that allows for non-linear changes in speed. is controlled largely by timelines. The rate that the timeline plays back is controlled by how far the analogue trigger is pulled. Deceleration works in the same way, but instead reverses the timeline. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/AccelerationController.png)
![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Acceleration.png)

Note that while the timeline takes 15 seconds to reach max speed, the returned value is normalized to being a float between 0 and 1. In the "RunningSpeed" function the "SpeedMultiplier" variable returned by the timeline, is multiplied by the "MaxSpeed" floating point variable. Additionally the Walking speed of the character is added to this allowing for a smooth transition between walking and running. This leads to running from a complete stop and running from walking to have the same initial running speed.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/RunningSpeed.png)