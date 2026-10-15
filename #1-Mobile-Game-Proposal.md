# **Basic Overview**
### **Game Concept**
 - Planet Protector
	 - You run a company protecting planets 1 at a time.
		 - Once a planet has survived a certain amount of waves, you can sell the Defence System back to the planet for large amounts of Company money.
		 - Once a player cashes out they move on to the next planet.
	 - You can purchase equipment and equipment upgrades for the planets.
	 - You can purchase offensive upgrades.
		 - Satellite weapons
	 - The planet can be attacked from
		 - Asteroids
		 - Aliens
		 - Other people wanting to destroy the planet
	- When under fire, there is a chance some previously purchased weapons can be locked again and have to be re-purchased.
    - When not playing the game, the player can earn offline money for when they return.

### **Core gameplay loop**
Upgrade and purchase equipment -> Run wave -> Survive

### **Mobile Information**
- The mobile app will be initially made for android but if I have extra time available, an IOS version will be attempted.
- The game is intended to be played in Portrait with 1 hand, no landscape mode will be made available.
- The game is intended for people who enjoy playing games in quick sessions (they can load the game, buy some upgrades with the offline money and then leave again).

## **Detailed Explanation**

### **How the player starts**
- When a player loads the game they will be given an initial lump sum of money to put into whatever they want.
- The player will have to manually push a button starting the next attack, they will then have to go up against a randomised attack.
- After the attack has ended the player can level up their equipment and buy new equipment.

### **How does a player Finish The Level**
- Once a player has survived a certain amount of waves they will have the option to sell their defence system.
- A defence system is graded based on the level of equipment of how much equipment. This grade decides how much money to sell the company for.

### **Currency**
- There will be 2 types of currency, Planet currency, and business currency.
	- Planet currency is earned after defending off against a wave and is used for upgrades.
	- Business currency is earned after selling off a Defence System. This currency can be used to purchase Planet Currency, or purchasing extremely powerful defence systems.

### **Mobile Framework**
- The game will be played and controlled with buttons navigating the player to what they need to get to. There will not be a joystick that the player can use to play the game.
- The game will have haptic feedback so when something happens in the game, the player will be able to feel it. This would be purchasing an upgrade, or defending the planet.
- The game will also have local notifications reminding the player to come back and play. These notifications will tell the player how much cash is awaiting them upon their return.
- Cloud save, allowing the player to save their progress.
- If I have enough time I will also try and add a Leader board of all the top businesses.

### **Offline Play**
- When a player is not actively playing the game, they will earn some money, this money will be "Cash earned while defending planet". This will be a random amount based on how long they are gone for.
	- The longer they don't play the game for, the more money they will get.

## **Designs**
- Main Look
	- Shows the planet your defending
	- Shows the button to show upgrade menu
	- Shows settings button
- Upgrade Menu
	- Show the available upgrades and purchases
		- Has a slider underneath to scroll through all the options
		- Tapping outside of the menu will make it disappear.
- Settings Menu
	- Shows 2 setting changes, Vibration and Volume.
	- Tapping on the settings icon will close it.

### **Main Look:**

<img width="648" height="1152" alt="image" src="https://github.com/user-attachments/assets/aa5b5137-ee64-46fd-81d5-bf3f5bf7185a" />

### **Upgrade Menu:**

<img width="648" height="1152" alt="image" src="https://github.com/user-attachments/assets/db390165-e8b2-484b-a920-19164c277506" />

### **Settings Menu:**

<img width="648" height="1152" alt="image" src="https://github.com/user-attachments/assets/d2f660fd-c880-4f0f-aa3e-51b09ff349bc" />

