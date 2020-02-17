## Enter Flight (Bottom Face Button)
When the player is in the air but not flying, pressing the bottom button will cause them to enter flight. When flying the player is always moving forward, if not then they are falling. The same set of acceleration timelines that control running speed control forward flight speed. This allows for consistent forward speed and a smooth transition between running or walking to flight. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/timelines/Acceleration.png)

On entering the flight movement mode,  the current forward speed is taken into account and the acceleration timeline is adjusted. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Enter_Flight.png)

## Exit Flight

Exiting flight and returning to a running or walking state is caused by coming into contact (having a distance of less than 1) from a floor.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Exit_Flight_1.png)

When this transition occurs the running velocity needs to be set. While both flight and running velocities, both work on the same acceleration curves, this on its own does not account for the z dimension to flight velocity. So the horizontal (XY) element of velocity is all that's carried forward. So if the player flys straight into the ground, they will lose all speed, but if they smoothly glide into the ground traveling at a pitch close to 0 relative to the ground, most of their speed will be carried forward. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Exit_Flight_2.png)

Further if the player is flying at less than the maximum walking speed, the characters speed will be set to zero on landing. This allows for short hops of flight for more precise platforming at low speeds. 

Finally, on impact with the ground, the characters pitch and roll are set to zero, and flight specific variables are set to false. 

## Pitch and Yaw (Left Stick)

Pitch and yaw work as expected. pushing in a direction rotates the character in that direction scaled by the intensity of the sticks direction. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Fight_Controls.png)

## Flapping (Bottom Face Button)
Flapping provides a brief change of velocity normal to the player characters current facing. The player must wait for the flapping animation to end before they can flap again. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Flap.png)

Note that the flap velocity uses a timeline to control the changes. This allows for a smoother look and feel. 

## Dash (Left Face Button)
While holding the Dash button the player character dashes forward in the air, with a backward push of its wings. while this button is held, the character's wings are not unfolded, and so the character will fall slightly while the dash is held.

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Air_Dash.png)

If this button is held for more than 1 second the player begins to dive. Diving logic is not yet fully implemented, but the idea is that the character will begin to fall faster than normal by diving through the air. 

## Rolling (Left Bumper and Right Bumper)
By holding the left or right bumper the character rolls while flying. 

![](https://raw.githubusercontent.com/jcowan097/LapwingGame/master/Screenshots/BluePrints/Roll_Control.png)