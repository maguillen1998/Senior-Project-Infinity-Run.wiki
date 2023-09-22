# UNFINISHED NEEDS ADDITIONAL FORMATTING

[Google Docs File](https://docs.google.com/document/d/1B_DpcfxgzrCpSn5wRaGhlpcR61V9ZCCQ8H3kQObDOSo/edit)


Level generator
Platform placement
Requirements
Need to place them within reach of the previous platform
The platforms need to be placed no higher on the y-axis than the maximum jump height
(brainstorming the maths)Must consider the distance between platforms as well since it takes a number of seconds to reach the maximum jump height. It is more accurate to say that they must be placed no higher on the y-axis from the last platform than the maximum jump height at that distance. This can be found by calculating the distance between the platforms and dividing it by the PC’s velocity in units/second. That gives us the time it will take the PC to reach the platform. We can use this to determine the maximum jump height at that many seconds of pressing the jump button. This effectively provides us with the maximum height difference between the platforms needed to be able to jump to it.
The platforms need to be placed no further apart on the x-axis than the maximum jump distance. This can be found by dividing the distance between platforms by the user's velocity in units/second. This gives us the time in seconds it will take to span that distance along the x-axis. We can compare this to the PC’s jump duration in seconds to see if the distance is able to be spanned by the PC’s jump.
It will use a preloaded set of platforms. They will be placed on the right side of the camera and will be recycled once they are off-screen
Platform
The platform will be a 1-unit long square. These can be joined together to form interesting macro platforms.
Alternatively, for simplicity's sake, we can use preconstructed platforms 3 units wide and half a unit tall. This may avoid unforeseen issues with placing the square platforms 
Player controlled elements
PC
Controls
Is constantly moving to the right side of the screen.
User input allows jumping based on the duration of input
Can only jump when touching the ground
Animations (it may be helpful to apply the state logic for the animations to the PC as a whole. This may assist when scripting behaviors that only occur in specific states)
Jumping
This state is entered when the PC is not grounded
Running
This state is entered when the PC is moving along the x-axis
Idle
This state is entered when the PC is not moving at all.
Stats to track
Number of Coins gathered
Obstacles
Spikes
Spikes placed on platforms must be avoided. 
If touched by the PC, it Hurts them, triggering a game over
Items
Coins
Coins must be touched by the PC to be “picked up”
Coins contribute to the Player’s score
Background
We need a scrolling background with multiple layers at varying depths along the z-axis to produce a parallax effect
We can use logic similar to the level generators platform recycling to recycle the background components as well.
Start menu (kept in its own unity scene for modularity)
Start game button 
To desktop button
Game over
Ends the gameloop and overlays the game-over menu
The game-over menu has
The user's coins collected
Represented as in integer
The users elapsed time
Measured in seconds
The users calculated score
This can simply be time * coins collected
A retry button
Resets the main gameplay scene and initiates a new game
A quit to main menu button
Loads in the main menu scene
A quit to desktop button
Exits to the desktop


## Checklist for work that needs to be done for MVP
Level Generator:
Develop a procedural-level generation system.
Implement platform placement logic within reach of the previous platform.
Ensure platforms are not placed higher on the y-axis than the calculated maximum jump height.
Calculate the maximum jump height based on the distance between platforms and the PC's velocity.
Ensure platforms are not placed further apart on the x-axis than the maximum jump distance.
Calculate maximum jump distance based on PC's jump duration and velocity.
Create a system to preload and recycle sets of platforms on the right side of the camera.
Platform:
Design and create platform assets (1-unit long square or preconstructed 3-unit wide platforms).
Implement platform behaviors, including collisions and recycling. 
Potentially implement tags for the platform. Ie ground, walls, etc…
Player Controlled Elements:
PC
Implement the PC's constant movement to the right side of the screen.
Need to be able to control PC velocity using a variable
Develop user input controls for jumping based on input duration.
Implement jumping mechanics, allowing PC to jump only when grounded.
Create PC animations for jumping, running, and idle states.
Apply state logic for animations to the PC.
Track the number of coins gathered.
Obstacles:
Implement spike obstacles on platforms.
Define spike behaviors, including avoidance and triggering a game over if touched.
Sliders that allow you to alter the rate of placement for spikes.
This can be used to modify the placement rate over time
Items:
Create coin collectibles.
Implement logic for collecting coins.
Ensure collected coins contribute to the player's score.
Background:
Design and create multiple layers of background components for parallax scrolling.
Develop logic for recycling background components to create the parallax effect.
Foreground elements would be cool too like trees and stuff
It could also be an obstacle in itself by blocking vision
Start Menu:
Design the start menu user interface.
Implement "Start Game" button functionality.
Implement "To Desktop" button functionality.
Game Over:
Design the game over screen user interface.
Display the number of coins collected by the user.
Display the user's elapsed time in seconds.
Calculate and display the user's score (time * coins collected).
Implement a "Retry" button to reset the gameplay scene and start a new game.
Implement a "Quit to Main Menu" button to load the main menu scene.
Implement a "Quit to Desktop" button to exit the game.
