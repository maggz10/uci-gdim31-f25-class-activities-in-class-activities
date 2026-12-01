# in-class-activities
## Devlogs
### W1
After moving the camera off the Cat GameObject, the camera will not follow the cat when I play the game and moving the cat.
This is the link to Itch page: https://maggz10.itch.io/in-class-activity-1
### W2
The r, g, b variables are floats instead of ints, bools, or strings because they store decimals instead of whole numbers, true/false, or text.

The _bounce variable is an int instead of other variable types because it stores whole numbers.

The line of code in Step 4 of Part 2 is broken because it does not have a "f" after the number, it also does not have ";" at the end of the line of the code.
### W3
table #17
1. The output of this method is a string. The parameters are the character's friendship level, which is a int from 1 to 5, and a boolean for the flag.

2. The parameter of this method is a float from 0 to 1. There's no output.

3. The output of this method is a boolean. The parameter of this method is a float to represent time.

A class is like a blueprint for a car. When the class becomes a Component in Unity, it can be attached to a GameObject to give it specific features and behaviors. Member variables are the car's traits, such as color, speed, and fuel level. Methods are the things the car can do. 

The color of the ball gets brighter because the color multiplier keeps increasing every time it bounces.

### W4
table #17
1. I added Rigidbodies to cat and soccer ball because they need to be doing physics simulations such as standing, bouncing. The Goal has is trigger setting checked on its collider because it does not need to be moved around.

2. The game did not worked perfectly the first time I tried. I changed the cat w4 rigidbody to connect with Cat regidbody to fix it.

### W6
1. I need a Transform variable to store the target GameObject that the deer will walk towards. It should be [SerializeField] so I can assign the target in the Unity Inspector. I also need a NavMeshAgent variable to store the deer’s NavMeshAgent component.
2. Start() method that runs once when the game begins.
3. In Start(), use GetComponent<NavMeshAgent>() to get the NavMeshAgent component attached to the Deer GameObject. Also use the NavMeshAgent's SetDestination() method to tell the deer to walk toward the target's position.

### W7
Activity 1: My part is Math, https://docs.google.com/document/d/1W83E18EwXXSdkScO6OmRU6EeHu7ACjFLijvjSUNB8QA/edit?usp=sharing
Activity 2: 
1. I need variables speed, cat, isChasing
2. I need methods Start(), Update(), StartChasing(), StopChasing()
3. Start() method should gets the Cat reference and calls StartChasing(). Update() method should checks isChasing. If it is true, the bat moves toward the Cat using its speed. StartChasing() method should sets isChasing to true. StopChasing() should sets isChasing to false.

### W8
The code in Step 2 used Vector3.forward, which always moves the Muskrat in the world’s forward direction. This was incorrect because it did not account for the direction the Muskrat was facing. Using transform.forward fixes this because it moves the Muskrat in the direction it is currently facing.

### W9
This is the drawing:
https://docs.google.com/document/d/1R4EA6nM4H4N9eVCOL5yd7b_DKLYYtCJnHjEnYstXoxs/edit?usp=sharing

In today's class, I did the drawing and basic planning of my final. I forked the 2d example and started on the environment.

### W10
https://docs.google.com/document/d/1R4EA6nM4H4N9eVCOL5yd7b_DKLYYtCJnHjEnYstXoxs/edit?tab=t.0

In today's class, I added more to the backgrounds and put more items. I also coded on the explosion effects for the items.

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
