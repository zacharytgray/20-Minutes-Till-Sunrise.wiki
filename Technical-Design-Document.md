**Asset List & External Libraries:**
- Zach: No libraries used
- Aiden: Simple Urban Building Pack: https://assetstore.unity.com/packages/3d/environments/urban/simple-urban-buildings-pack-1-33563  
Low Poly Street Pack: https://assetstore.unity.com/packages/3d/environments/urban/low-poly-street-pack-67475
- Brandon: Zombie Sample: https://assetstore.unity.com/packages/3d/characters/humanoids/fantasy/character-pack-zombie-sample-131604
- Bryson: No libraries used

**Class Assignments:**
- Zach's classes: 
BoundsCheck: Keeps the player and zombies on the map so they can't walk off the ground assets.
PlayerController: Controls player, taking in elements from the other classes to synthesize information and make player movement and actions fluid.
LivesRemaining: Keeps track of and updates the current amount of lives on the screen.
Bullet: Instantiates bullets and controls their movement and destruction.
Shooter: Controls the gun, primarily where bullets spawn from and their initial direction.  
- Aiden's classes: 
TMTS: Manages the overall control of the gameplay scene and passes the score achieved to the game over screen.
- Brandon's classes:
ZombieCharacterControl: Makes the zombies walk toward the player wherever the player is.
ZombieSpawner: For a single spawner, spawns the number of zombies you would like alive at a single time.
ZombieManager: Controls the waves of zombies, respawning zombies after all were killed.
- Bryson's classes:
ButtonPress: Handled the functionality of the title & game over screen buttons
GlobalGameOver: Handled methods related to the passing of the final score to the game-over screen
ScenesManeger: Handled methods related to transitioning from one scene to the next
GlobalValues & ScoreTracker: Debug classes used for testing the title & game-over UI


**Code Organization:**
![Game Design UML (1)](https://user-images.githubusercontent.com/122414184/236730091-4cd227db-6bab-4048-8685-c896c4cc45b2.png)


**Coding Guidelines:** None

**Branching Policy:**
Generally, we stuck to our own branches and kept working on the assigned portions of the project. When we did a small step, we would merge with main so we were all on the same page. Each branch (named with each of our members' first names) was used to work on our own, individual work.


