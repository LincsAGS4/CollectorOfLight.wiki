Story = As an explorative gamer, I want the game to have infinitely generating terrain so that I don't feel constrained within a limited game world.

Estimated Time = 4hrs  
Acceptance Criteria 1 =  Generation must be seamless and infinite.  
Acceptance Criteria 2 = Landscape must have hills, but not be too erratic.  
Acceptance Criteria 3 = Generation must occur at runtime without causing lag.  
Status = Alex  

---


Story = As a player, I want the light collectables to be generated in strings so that I can easily collect many of them in one sweep.

Estimated Time = 4hrs  
Acceptance Criteria 1 = Orbs must be generated in lines of 5 to 15.  
Acceptance Criteria 2 = Lines must be mostly straight with only a slight bend.   
Acceptance Criteria 3 = Graphical lines should link orbs, and they must sever when one of them is picked up.   
Acceptance Criteria 4: Orbs should generate far ahead of the player so that they don’t appear to pop in.  
Status = Alex  

---

System = The game needs a main menu which can take players into the game, exit the game and display a screen explaining the game's controls.  

Estimated Time = 4hrs  
Acceptance Criteria 1 = A "Start Game" button which takes the player into a new instance of the gameplay itself.  
Acceptance Criteria 2 = A "Gameplay Explanation" button, which takes the player to a screen that informs them how to control the game and the game's goals.  
Acceptance Criteria 3 = An "Upgrade Store" button, currently liking nowhere until the upgrade system is implemented.  
Acceptance Criteria 4 = An "Exit Game" button, which closes the game down.  
Status = Conner  

---

Story = As a player, I want a detailed model for the Ellek to be created so that the only object permanently on-screen is not boring.  

Estimated Time = 8hrs  
Acceptance Criteria 1 =  Final polycount should be no larger than 5000 polygons for the model.  
Acceptance Criteria 2 = The Ellek Model should look like the design document Ellek.  
Acceptance Criteria 3 = The model should be rigged for later animation.   
Status = Matt  

---

Story = As a player, I want large trees to be generated atop the hills in the game to serve as landmarks for navigation.  
  
Estimated Time = 4hrs  
Acceptance Criteria 2 = Final polycount should be between 5000-6000 polys.
Status = Matt

---

Story = As a wheelchair user, I want the game to be controllable with a Kinect and my chair so that I don’t have to use a controller to engage with a movement game.  

Estimated Time = 4hrs  
Acceptance Criteria 1 =   
Status = Conner

---

Story = As someone who is easily distracted, I want multiple powerups in the game so that the I am doing more than just collecting light.  

Estimated Time = 4hrs  
Acceptance Criteria 1 = All four types of powerup can be spawned.  
Acceptance Criteria 2 = All powerups interact with the player to produce the appropriate effect.  
Acceptance Criteria 3 = The effect of powerups can be increased as stated in the design document.  
Status = Alex  

---

Story = As Brandon, I want the game's obstacles to be varied so that the game world doesn't appear bland and repetitive.

Estimated Time = 4hrs  
Acceptance Criteria 1 = All five types of immobile obstacles must be implemented.  
Acceptance Criteria 2 = Each type of obstacle must have random variation.
Acceptance Criteria 3 = Large tree obstacles must only spawn at the top of hills.  
Acceptance Criteria 4 = Log obstacles must roll down hills and only spawn near the bottom of them.  
Status = Alex

---

Story = As Brandon, I want the powerups to be distributed amongst obstacles so that they're not simply in my path and blend into the environment naturally rather than standing out and breaking immersion.  

Estimated Time = 2hrs  
Acceptance Criteria 1 = Powerups generate over distance like the obstacles and light.  
Acceptance Criteria 2 = Powerups only generate in close proximity to obstacles, but do not overlap obstacles.  
Status = Alex  

---

Ready Story: As a fantasy gamer, I want a variety of fantasy fauna to live in the world, so the world that feels full of life and populated, and is more immersive.  
Estimated Time = 8hrs  
Acceptance Criteria 1 = Final polycount should be between 1-2 thousand polygons for the completed models.  
Acceptance Criteria 2 = The models should look like 3D recreations of the original designs.  
Status = Matt  

---  

Ready Story: As a fantasy gamer, I want the fantasy fauna to walk/move around like their corresponding animals.  
 * Task 1 = Bone and Rig all animals for animating.  
 * Task 2 = Animate the models using the rig provided from above.  
 * Estimated Time = 4hrs  
 * Acceptance Criteria 1 = The finished animations should look as realistic as possible to give the animals a more natural look.    
 * Status = Matt  

---

System = The Ellek needs to move around and its speed should adjust to the steepness of the terrain.  

 * Estimated Time = 4hrs  
 * Acceptance Criteria 1 = The Ellek should move at a constant speed on flat surfaces.  
 * Acceptance Criteria 2 = The Ellek's speed should adjust if it is moving on a slope (faster going downhill, slower going uphill).  
 * Acceptance Criteria 3 = The speed at which the Ellek can turn should be constant, but adjustable through code.  
 * Acceptance Criteria 4 = The Ellek's model should always be rotated relative to the surface it's travelling over.    
 * Status = Conner  

---

Story = As Henry, I want an end condition in the game so my experiences are separated.  


 * Estimated Time = 2hrs  
 * Acceptance Criteria 1 = Player takes damage when they hit obstacles.  
 * Acceptance Criteria 2 = Player becomes disabled for a small amount of time when they hit an object so that they don't continuously hit the obstacle.  
 * Acceptance Criteria 3 = Player becomes immune to obstacles for a short period of time after hitting one.  
 * Acceptance Criteria 4 = Game ends when the player has no health left.  
 * Status = Alex  

---

Story = As a player, I want the game to be filled with obstacles so that the game is challenging.    

Estimated Time = 4hrs    
Acceptance Criteria 1 = Obstacles must be spawned in front of the player.  
Acceptance Criteria 2 = The rate of obstacle generation must scale with the amount of light the player has collected.  
Status = Alex  

---

Ready Story = As Brandon I want a random amount of fruit to be generated on the trees, that falls off and rolls down hills to serve as mobile obstacles.  

Estimated Time = 4hrs  
Acceptance Criteria 1 = Fruits spawn on Large trees and fall when the player gets close  
Acceptance Criteria 2 = Player affected when colliding with fruit as if they were an obstacle  
Status = Ashley  

---

Ready Story = As someone seeking immersion (Brandon), I want the animals in the game to move differently and believably so that they don't seem out of place.  

Estimated Time = 8hrs
Acceptance Criteria 1 =  
Status = Alex  
Tasks:
* Task 1 = Implement Snool AI. 
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 1 =  
  * Status = Alex  
* Task 2 = Implement Piggum AI.
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 2 =  
  * Status = Alex  
* Task 3 = Implement Tribbet AI.
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 3 =  
  * Status = Alex  
* Task 4 = Implement Quirrel AI.
  * Estimated Time = 2hr  
  * Acceptance Criteria 1 for Task 4 =  
  * Status = Alex  
* Task 5 = Implement Ellek AI.
  * Estimated Time = 2hr  
  * Acceptance Criteria 1 for Task 5 =  
  * Status = Alex  

---

Ready Story = As Brandon Lowe, I want the landscape to look like a flourishing grassy field so that I will be immersed in the natural looking environment.  

 * Estimated Time = 4hrs
 * Acceptance Criteria 1 = Landscape should be full of tall grass.
 * Acceptance Criteria 2 = Grass should sway in the wind.
 * Acceptance Criteria 3 = Grass should have variation to make it appear more natural.
 * Status = Alex

---  

User Story = As Sophie, I want the collectables to be bright and obvious so that I can notice them from far away, making the game easier for me."
 * Estimated Time = 2hrs
 * Acceptance Criteria 1 = All collectables are easily noticeable.
 * Status = Alex
Tasks:
* Task 1 = Appearance of Light Orbs.
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 1 = Light orbs should be very bright.
  * Acceptance Criteria 2 for Task 1 = Light orbs should look as they are described in the design document. 
  * Status = Alex  
* Task 2 = Appearance of Fireflies.
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 2 = Fireflies should fly around in an insect-like manner.
  * Acceptance Criteria 2 for Task 2 = Fireflies should look like flies, not fuzzy dots.
  * Acceptance Criteria 3 for Task 2 = The area that the fireflies can be interacted with should be very bright and noticeable.
  * Acceptance Criteria 4 for Task 2 = The fireflies should be easily distinguishable from light orbs.
  * Status = Alex 

---

Ready Story = As Brandon I want all the completed art to be put in to the game so I can see how the game will look

 * Estimated Time = 4hrs
 * Acceptance Criteria 1 = All available artwork is in the game
 * Acceptance Criteria 2 = Art is to scale and does not look out of place
 * Status = Ashley

---

Story = As Sophie, I want the game to lower its difficulty when I hit obstacles so that I can get better at the game at my own pace rather than hurtling towards obstacles over and over again.  

 * Estimated Time = 2hrs
 * Acceptance Criteria 1 =  Punishment for collision should be a loss of light, speed and object spawn-rate, not lives.
 * Acceptance Criteria 2 = Light orbs should fly out of the player, scattering in a radius, when the player hits obstacles.
 * Acceptance Criteria 3 = Player must be able to pick up the dropped light orbs.
 * Status = Alex

---

Story = As an animal enthusiast, I want the animals to appear to act in herds so that I can see more of them acting like real animals and therefore be more immersed in the world.  

 * Estimated Time = 1hr
 * Acceptance Criteria 1 = Animals should spawn in small groups.
 * Acceptance Criteria 2 = More animals should spawn when more light is collected.
 * Acceptance Criteria 3 = A variety of animals should spawn, but there should be only one type of animal per group.
 * Status = Alex

---

Story = As a gamer driven by high-score, I would like some form of rare collectable so that I can work towards collecting them for bonus points.  

 * Estimated Time = 2hrs
 * Acceptance Criteria 1: Hidden collectable model should look like a gem.
 * Acceptance Criteria 2: Gem should have an intermittent sparkle effect.
 * Acceptance Criteria 3: Gems should be able to take a random colour, but never be a similar colour to light orbs.
 * Acceptance Criteria 4: As they are small, gems should be indicated by a faint column of light.
 * Acceptance Criteria 5: Gem spawn rate should be constantly very low so they are rare.
 * Status = Alex

---

Story = As a visually impaired person, I want the user interface to be large and simple so that all the information I need is easily visible without clutter.  

 * Estimated Time = 1hr
 * Acceptance Criteria 1: Light should be shown by a rotating light orb model.
 * Acceptance Criteria 2: Gem should be shown by a rotating gem model.
 * Acceptance Criteria 3: As the player collects light, a white vignette should fade in.
 * Acceptance Criteria 4: The GUI should scale with the screen size and support both 16:9 and 4:3 aspect ratios.
 * Acceptance Criteria 5: Any text should be very large and contrast the colours of the game.
 * Status = Alex

---

Story = As someone seeking immersion, I want the animals in the game to fit the game world so that the world seems cohesive. 

Ready Story: As a fantasy gamer, I want a variety of fantasy fauna to live in the world, so the world that feels full of life and populated, and is more immersive.  
 * Estimated Time = 8hrs  
 *  Acceptance Criteria 1 = Final polycount should be between 1-2 thousand polygons for the completed models.  
 * Acceptance Criteria 2 = The models should look like 3D recreations of the original designs.  
 * Status = Matt  
 *  Tasks:  
 * Task 1 = Rework models to a higher quality.  
 * Estimated Time = 8hrs  
 * Acceptance Criteria 1 for Task 1 = Final Models should be between 1-2 thousand polygons for each completed model  
 * Acceptance Criteria 2 = The creatures should look like 3D recreations of the original designs  
 * Status = Matt  



Ready Story: As a fantasy gamer, I want the fantasy fauna to walk/move around like their corresponding animals.  
 * Acceptance Criteria 1 = The models should be rigged so that they can later be animated.   
 * Task 1 = Bone and Rig all animals for animating.  
 * Task 2 = Animate the models using the rig provided from above.  
 * Estimated Time = 4hrs  
 * Acceptance Criteria 1 = The finished animations should look as realistic as possible to give the animals a more natural look.  
 * Status = Matt  

---

Ready Story = As someone seeking immersion, I want the flora to look organic and detailed so that those objects seem believable.
Estimated Time = 4hrsAcceptance Criteria 1 = Individual flowers to populate the world
Acceptance Criteria 2 = Bushes to populate the world
Acceptance Criteria 3 = Trees for the world
Status = Completed

---

Story = As a player, I want to hear different effects for critical events such as taking damage and collecting power-ups, so that important information is made obvious to me.

 Estimated Time = 4hrs
 Acceptance Criteria 1 = Audio special effects are in the game project
 Acceptance Criteria 2 = Audio special effects are triggered by the appropriate event
 Acceptance Criteria 3 = Branch uploaded to Github
 Acceptance Criteria 4 = Branch merged to Master
 Status = Completed

---

User Story = As Sophie, I want the collectables to be bright and obvious so that I can notice them from far away, making the game easier for me."  
 * Estimated Time = 2hrs  
 * Acceptance Criteria 1 = All collectables are easily noticeable.  
 * Status = Alex  
Tasks:  
* Task 1 = Appearance of Light Orbs.  
  * Estimated Time = 1hr  
  * Acceptance Criteria 1 for Task 1 = Light orbs should be very bright.  
  * Acceptance Criteria 2 for Task 1 = Light orbs should look as they are described in the design document.   
  * Status = Completed    
* Task 2 = Appearance of Fireflies.  
  * Estimated Time = 1hr    
  * Acceptance Criteria 1 for Task 2 = Fireflies should be bright.  
  * Acceptance Criteria 2 for Task 2 = Fireflies should be distinguishable from light orbs.  
  * Acceptance Criteria 3 for Task 2 = Fireflies should move like flying insects.  
  * Status = Pending    

---

Story = As a player, I want to hear a large selection of a variety of sounds. 
 * Estimated Time = 2 Hrs  
 * Acceptance Criteria = A variety of audio effects are added to the game  
 * Status = Completed  

---

User Story: “As Sophie, I want the game to lower its difficulty when I hit obstacles so that I can get better at the game at my own pace rather than hurtling towards obstacles over and over again.”
* Estimated Time = 2 hours.  
* Acceptance Criteria 1: Punishment for collision should be a loss of light, speed and object spawn-rate, not lives.  
* Acceptance Criteria 1: Light orbs should fly out of the player, scattering in a radius, when the player hits obstacles.  
* Acceptance Criteria 2: Player must be able to pick up the dropped light orbs.  
* Status: Accepted  

---

Task 2: Appearance of Fireflies.
* Estimated Time = 1 hour.  
* Acceptance Criteria 1: Fireflies should fly around in an insect-like manner.  
* Acceptance Criteria 2: Fireflies should look like flies, not fuzzy dots.  
* Acceptance Criteria 3: The area that the fireflies can be interacted with should be very bright and noticeable.  
* Acceptance Criteria 4: The fireflies should be easily distinguishable from light orbs.  
* Status: Accepted  

---

User Story: “As an animal enthusiast, I want the animals to appear to act in herds so that I can see more of them acting like real animals and therefore be more immersed in the world.”
* Estimated Time = 1 hour.  
* Acceptance Criteria 1: Animals should spawn in small groups.  
* Acceptance Criteria 2: More animals should spawn when more light is collected.  
* Acceptance Critera 3: A variety of animals should spawn, but there should be only one type of animal per group.   
* Status: Accepted  

---

As Sophie I want the UI to have a clear meaning so that I don't have to spend time learning what everything means while playing the game  

    * Estimated time: 2 hours  
    * Acceptance criteria 1: UI shows gems, light and turn angle  
    * Status: Ashley  

---

As Henry I want the gem pickups to record accurately so that I don't score more points than I should be scoring, then I want this displayed on screen.  

    * Estimated Time: 2 hours  
    * Acceptance Criteria 1: Each gem gives the player one gem point  
    * Acceptance Criteria 2: Method for getting score and displaying it  
    * Status: Ashley   

---

As Brandon I want the input controls to be as refined as possible so that playing the game is as simple as it can be and doesn't have too many errors  

    * Estimated Time: 2 hours  
    * Acceptance Criteria 1: Turning stops when the player reaching the maximum angle  
    * Status: Ashley 

---


