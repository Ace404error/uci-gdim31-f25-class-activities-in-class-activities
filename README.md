# in-class-activities
## Devlogs
### W1
1. When the camera is moved out of the Cat GameObject parent group, the camera no longer follows the cat. That is, the camera won't move when the player presses the arrow keys.

2. Error: "Host type is not matching any asset type at Path Packages/com.unity.render-pipelines.core/Editor/Lighting/ProbeVolume/RenderingLayerMask/TraceRenderingLayerMask.urtshader.UnityEditor.AssetPostprocessingInternal:PostprocessAllAssets (string[],string[],string[],string[],string[],bool)"

### W2
1. Variables r, g, and b, are all floats instead of integers, bools, and strings because float values are essentially equivalent to decimals or fractions. As these variables are numerical, they wouldn’t be bools, which are true or false statements. By extension, they also wouldn’t be strings, as these are lines of text. Compared to float values, integers only represent whole numbers. If colors were to be represented accurately, the ball GameObject would have to cycle through color values that may not be equivalent to a whole number, hence, the reason for using float values over integer values.

2. Opposite to the r, g, and b variables, the _bounce variable represents a counter of how many times the ball GameObject bounces on the ground. As such, this value has to be an integer; it would be impossible to use decimal values to count the number of times a ball bounces.
 
3. There were two errors in this line of code. Not only was it missing a semi-colon, it was also missing the ”f” signifying the value to be a float, at the end of the 1.0. Without the semi-colon, it is as if the line of code never ended; the computer was expecting more details. Without the “f” at the end of 1.0, the computer attempted to read the value as a whole number, resulting in an error.


### W3

#### Activity 1:
1. Table 9, parameters = bool, return type = string

    You’re building a visual novel, and you’re writing a method named GetResponse that gives you a character’s text response to a player’s dialogue choice. The relevant data for the dialogue choice are the player’s current friendship level with the character and a flag that tells you whether or not the player knows the character’s secret.

2. Table 9, parameters = float

    You’re building a horror game, and you’re writing a method named SetLightDimness that makes the room’s lights brighter or darker based on the player’s current sanity level. The player’s sanity level is a number that goes from 0% - 100%. The method changes the light itself, so it doesn’t need any output.

3. Table 9, parameters = float, return type = bool

    You’re building a rhythm game, and you’re writing a method named DidPlayerHitBeat that tells you whether or not the player accurately hit a beat based on the time that they pressed a key.

#### Activity 2:



#### Activity 3:
1. I think the balls get extremely bright if they bounce too many times because there is no parameter to reset their brightness after reaching a certain level.

### W4

Table #10


1. The cat object and the ball object should both have Rigidbody components, as they both need to be able to bounce and move around. These objects however, don't need the IsTrigger box checked. This is because checking this box would prevent these objects from having physics interactions. On the other hand, the goal object does need the IsTrigger box checked because it should not move when the cat or ball crash into it; we are only checking if the ball rolls into it. It doesn't need to move at all, so it doesn't need a Rigidbody component.

   
3. My game didn't work the first time. The Cat and ball objects were both spinning extremely rapidly when they collided with each other. Additionally, the cat object was spawning in the air. I had all of the colliders and IsTrigger boxes correct, the issue ended up being the size of the collider on the cat object. I was able to figure out that I could only change the size of the collider by going into the scene tab. I couldn't edit it at first because I was in the game tab.  
   
### W6


1. We need a member variable to represent the Transform of the GameObject the deer will walk towards, as this value needs to be able to be changed in the inspector. 

2. This class needs the Start() method to signal the deer to go forward once the game runs. As specified in the directions, it also needs to use the GetComponent<> method to get the NavMeshAgent Component on the Deer gameObject. 

3. Between both of these methods, nesting the GetComponent<> method inside the Start() method should ensure that the deer moves toward the cat once the game runs.

### W7

Activity 1:
1. I predict that [SerializeField] _speed and _playerTransform will be needed as member variables.


2. This class needs both Unity and user created methods. Methods such as public stopChasing() and public startChasing(), while Start() and Update() are from Unity.

3. For the user created methods, public stopChasing() should disable the bats moving toward the player, and public startChasing() should enable the bats moving toward the player. For Unity methods, Start() should be used to check if startChasing or StopChasing is enabled and enable startChasing, while Update() should do the same and enable or disable the bats' chasing according to their distance from the player every frame.


Category Assignment: Math 
https://docs.google.com/document/d/1Fn9TGFlxzcsuaW2vjqgng_0IyirIMh9iUS6c1-b-k7M/edit?tab=t.0

### W8
1. I didn't actually end up figuring out what exactly was wrong in Step 2, and therefore, was inable to fix the code. At first, I was completely at a loss, as there were no errors in this line of code. However, after playtesting the game several times, I discovered that this line of code doesn't move the Muskrat forward once it is facing a direction different from its spawn direction. I have an inkling that this has something to do with the application of the local versus world space. I noticed that when the rat moves in a direction different from its spawn direction, the camera doesn't follow its movements. This causes it to look like it's moving diagonally, backward when the W key is pressed, and forward when the S key is pressed. I surmise that this is because it is operating on in the world space, rather than its own local space like it should.

### W9 
1. https://docs.google.com/drawings/d/1gb887qpqrgjlWDwVVKksUCu7pm3PMif0XFoIop3I1fA/edit


2. 
    - Finally fixed all animation errors. My walking animation wasn't working properly because I had the forward/back and left/right movements in separate if statements. My jumping animation wasn't working properly because I had the _jumping bool nested in the if statement for the non-animated jumping motion. Due to this, the _jumping bool was only set to true as soon as the player pressed space, not while it was in the air, and it was set to false otherwise. To fix these, I simply moved the forward/back and left/right movements in a nested if statement, using else if to separate them, and I moved the _jumping bool to my ground collision methods.


    - Finally fixed double jumping. This issue was similar to how my jumping animation didn't work. I had accidentally voided the _isGrounded check in my code by having it in two different places, so the Katamari was still able to jump mid-air. To fix this, rather than having the _isGrounded bool in two places, I changed it so that it was only under the collision methods. I also changed my OnCollisionEnter() method to OnCollisionExit, to ensure that it checked whether or not the Katamari was on the ground.

 

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
