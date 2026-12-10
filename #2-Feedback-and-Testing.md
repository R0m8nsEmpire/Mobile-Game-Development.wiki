# Feedback 

### Background
I have added a background. This is a stary background which also rotates along with the planet.

<img width="488" height="477" alt="image" src="https://github.com/user-attachments/assets/8ad3797f-200e-4ec1-af8c-6044e8b65164" />


### Camera Shake and Hit Freeze
This has not been incorporated yet as I would consider this as Polish and something that should be added once all of the main game features have been added.

### UI
The UI has been improved from the feedback I was given. All UI Elements are now much larger and more legible for people to read. They also now have custom sprites to make them stand out more. Some of the text has also been replaced with Icons such as a gear for the settings, and a repeating symbol to show that you can enable auto loop.

<img width="261" height="101" alt="image" src="https://github.com/user-attachments/assets/f8d2244d-537a-48a4-b79b-805239b5a452" />


# Testing

### Device Details - 5th November
Android device - Moto G9 Play - Android 11
### Rotating the game to follow the rotation of the phone.
 - Test - Rotate the phone to see if the game follows the rotation
 - Expected Result - The game rotates to always face up
 - Result - The game assets rotated but it was not reliable
 - Fault - None.

### Save System - 11th December
 - Test - Play the game for a few minutes and have it save, reload the game to see if it saved.
 - Expected Result - The Game loads all the saved data.
 - Result - The game restart didn't update some UI after saving and loading
 - Fault - UI not showing the correct variable - Either not saving the variable, or not updating the UI
 - Action - Fixed  in Commit "78389d3" or branch merge #23. The UI was updating before the save data would load.

### Wave System - 11th November
 - Test - Play through 10 waves of the game until I earn a rebirth
 - Expected Result - Players can play through all 10 waves, upon the 10th their game restarts and they earn a rebirth
 - Result - The game grants a rebirth upon completing the tenth wave
 - Fault - None

### Defences loading on game reset - 11th December
 - Test restart the game after purchasing upgrades
 - Expected Results - All Upgrades are restored when the game is reset
 - Result - Missiles stop spawning after the game restarts and the shield defences do not appear
 - Fault - Upgrades not being restored on game restart
 - Action - Fixed in commit "0287f7c" or branch merge #23 - Adding a bool check which is saved and is marked true when missiles are bought. Then on game load if it is true it enables the spawning script for them. And the amount of shield defences enabled are saved and are then it enables only this amount when the game loads.