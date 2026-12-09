# Feedback 

### Background
I have added a background. This is a stary background which also rotates along with the planet.

<img width="488" height="477" alt="image" src="https://github.com/user-attachments/assets/8ad3797f-200e-4ec1-af8c-6044e8b65164" />


### Camera Shake and effects when enemies are destroyed
This has not been incorporated yet as I would consider this as Polish and something that should be added once all of the main game features have been added.

### UI
The UI has been improved from the feedback I was given. All UI Elements are now much larger and more legible for people to read. They also now have custom sprites to make them stand out more. Some of the text has also been replaced with Icons such as a gear for the settings, and a repeating symbol to show that you can enable auto loop.

<img width="261" height="101" alt="image" src="https://github.com/user-attachments/assets/f8d2244d-537a-48a4-b79b-805239b5a452" />


# Testing

### Device Details
Android device with 4gb of ram.
### Rotating the game to follow the rotation of the phone.
This is something that did go through some inital phases of trial and error. This was because I needed to find out which sensor needed to be used.
I first tried using the gyroscope which did work to an extent, however it wouldn't always rotate the objects to face up and depending on the orientation of the phone it wouldn't move them at all.

Afterwards I tried setting it up using the Gravity Sensor. This worked a lot better and is the one I ended up using. Using this sensor meant that the objects will always face upwards in the real world no matter the phones orientation. Doing it this way also meant that I could add an offset, so if the player is lying down they can reset the orientation, so the game is rotates to face the direction that would currently be up.

<img width="522" height="230" alt="image" src="https://github.com/user-attachments/assets/34b08c53-2114-4219-b33f-7f81a6f4b987" />

### Object Pooling
This is something that was done from the very beginning as to not use up too much performance on the phone.