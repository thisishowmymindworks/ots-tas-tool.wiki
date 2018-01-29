## Creating/editing
### Actions
Actions are the meat and bone of your TAS. They consist of two parts really. One is the frame number, and the second is an action or actions to take on that frame. You can add actions from the edit menu or, once you've added at least one, you can duplicate them using the button on the right of the row. 

For inputting the frame number you can either use the number keys, up/down keys to increase/decrease by 1, page up/down to increase/decrease by 10 or the scroll-wheel to scroll to the desired number. 

Here are the different actions broken down:
* **Horizontal:** Used for horizontal movement (left/right/stop). Importantly you define when to start doing the action, so you don't need to define it for every frame you want to move left/right. You just define the start frame, and then, when you want to to stop, you just set it to stop on that frame
* **Vertical:** Same as above, but for vertical movement
* **Teleshot:** Shooting a teleshot
* **Gauss:** Shooting a gauss gun shot
* **Jump:** Doing a full jump.
* **Custom jump:** This is used to define jumps with custom lengths. Here you can define the start and stopping point of the jump (or more correctly, start and stop of when the jump button is being held). This is needed if you need to do shorter hops, or if you are doing any advanced tricks that use boosted jumps in any way (circle jumps, LMOOB, chain jumps, etc). These tricks require you to hold the jump button for longer than a standard full jump.
### Comments
Comments can also be added to your TAS, though they do not affect the run at all. They are just there as a convenience, and to help keep things organized. It's simply a text box you can place at any point in your TAS.
### Re-order
Using the icon on the very left of any row, you can grab and re-position a row wherever you want it to be. It should be noted that the order of the rows do not affect the TAS in any way. It is only the frame number that is significant to the order the actions are taken. The only exception to this is if you have two opposite actions defined on the same frame. If you for example define both left and right on the same frame using two different rows, then the one that is the furthest down is the one that will actually be used.
***
## General TAS settings
At the top there are (currently) two general settings that apply to your TAS as a whole.
### Final boss start frame
This is a number input where, once you've gotten that far into your run, you can define the frame at which the boss fights start. Setting this will make it so you shoot every other frame (that's the max fire rate) in the final boss fight. It will only start shooting once the IGT goes above the frame count you've set. Mostly this is here because it would be a pain to manually define all the shots needed to take down the boss fight.
### Dialogue skipping
You can turn dialogue skipping on or off. Once turned on you need to define a frame at which to start skipping the dialogue. Dialogue will start being skipped once the IGT is equal to or greater than the defined frame. Keep in mind that if you set it to a number that is smaller or equal to the IGT in any of the save slots, the game will automatically press spacebar once you start the game. This will automatically start the save in slot 1. You can use this to your advantage (setting it to 0 will always automatically start the game, even if all the slots are empty), but if you don't want that to happen just keep the number above the highest IGT in your save slots.
***
### Running the TAS
To run the TAS you simply pick "Compile TAS and run OTS" from the "Install/run" drop-down menu. This will (assuming OTS is not already runnning), compile the tas to a .json file that the game can (assuming you have installed the TAS components) read and execute. You also have the option to run without compiling. This will not compile to a .json file, so it will essentially run the game using the version of the TAS that was created whenever you last ran it with compilation.