## Enter Flight (Bottom Face Button)
When the player is in the air but not flying, pressing the bottom button will cause them to enter flight. When flying the player is always moving forward, if not then they are falling. The same set of acceleration timelines that control running speed control forward flight speed. This allows for consistent forward speed and a smooth transition between running or walking to flight. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Acceleration.png)

On entering the flight movement mode,  the current forward speed is taken into account and the acceleration timeline is adjusted. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Enter_Flight.png)

## Pitch and Yaw (Left Stick)

Pitch and yaw work as expected. pushing in a direction rotates the character in that direction scaled by the intensity of the sticks direction. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Fight_Controls.png)

## Flapping (Bottom Face Button)
Flapping provides a brief change of velocity normal to the player characters current facing. The player must wait for the flapping animation to end before they can flap again. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Flap.png)