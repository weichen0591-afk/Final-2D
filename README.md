# GDIM 31 Final: 2D
## Devlogs
Wei Chen, He/Him

### Milestone 1
One technical problem I encountered while building my final game was that sometimes my cat could not jump even when it was standing on the ground. At first, I thought something above the cat was blocking it, or there was something wrong with my collider settings. However, after testing the game several times in different locations, I noticed that the problem could also happen when there was nothing above the cat. Therefore, I went back to my Player.cs script and checked how the game determines whether the player is standing on the ground. I realized that the OnCollisionEnter2D() method only checks when a collision first happens, which might cause the _isGrounded variable to become incorrect in some situations.
To solve this problem, I added an OnCollisionStay2D() method to my Player class. Inside this method, I used a for loop to check all the collision contact points with objects that have the Ground tag. Additionally, I detected if the normal Y of the contact was higher than 0.5f and if the vertical velocity of the player was lower or equal to 0.0f. If both conditions were met, I set _isGrounded to true. This allowed the game to keep checking whether the cat was standing on a surface instead of only checking when the collision first happened. After making these changes, I tested my game again, and the jumping worked much better. Through this experience, I learned that a problem in gameplay is not always caused by the settings in Unity. Sometimes, I need to go back to my code and think carefully about when a method runs and how it affects the game.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1 - [Chezz] (https://chezzthebat.itch.io/checkpoop-1-final)
I enjoyed playing your game, and I think the movement and jumping controls were easy to understand. I found that I was able to kick both of the required items and complete the checklist, but I noticed a few things that could be improved.

Bugs and suggestions:
1. When I pressed the space bar once, the cat played the kicking animation twice instead of just once.
2. The overall game background looked a little empty to me since there were no decorative items. I think by adding some of the furniture or wall decorations would make the level more interesting.
3. When I kicked a required item, the empty checkbox disappeared and was replaced by a green checkmark. I think the checkmark should appear inside the box instead of replacing the entire box.



#### Report 2 - [Rodrigo Cruz] (https://pearl-carp.itch.io/milestone-1-2d)
Hi, I really enjoyed playing your game, and I think the movement, jumping, and kicking animations worked very well. The key controls were all easy to understand, and I did not notice any major problems with the gameplay itself.

Bugs and suggestions:
1. I noticed that the timer in the top-right corner was not fully inside its background box. To fix that, I think adjusting the UI position or anchor settings would help keep the timer inside the box and make it easier to read.



### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)