# Design Brief
***Title:** Soul Diver

***Genre:** Physics-based Action/Puzzle

***Platform:** PC/Web

***Target Audience:** E for Everyone

# Concept
Soul Diver is a physics-based action/puzzle game where players dive deeper by destroying same-colored blocks that are clumped together. Block count and depth add to the high score. The player is required to watch out for obstacles and intact blocks falling above them.

***_"How Deep is your soul?"_**

# Game Level Requirements
***Minimum Number of Game Levels:** 3 levels to complete

***HUD:** High score, depth, and player health

***Camera Management:** to track the player when diving

***Scenes:** Menu scene, dirt scene (level 1), stone scene (level 2), fire scene (level 3), transition scenes between levels while player is falling, and an end scene.

# Game Objects
***Player:** A soul the player controls and the camera follows.

***Blocks:** objects that the player must destroy to proceed, without the player getting destroyed themselves when they fall. Some are indestructible or fight back.

***Depth Line:** marks the transition to a new layer. The player reaches and destroys it, then proceeds to the next depth level.

***Powerups:** Powerups that help the player, either by making them indestructible for a time, adding an extra life, or destroying a certain amount of blocks.

# Game Controls
***Movement:** Use A and D to move side to side. Use W to jump.

***Attacks:** Use S in mid-air to slam down and use J to attack the blocks.

***ESC:** Quits the game.

# Game Flow and Mechanics

***Start Screen:** Includes image, game title, instructions, and a start button.

***Main Gameplay:** The player moves the character left and right, choosing blocks to destroy beneath them based on what they can see. Blocks add points to the high score, and chain destroying them when they are the same color gives even more. Depth also adds points to the high score. So not only does the player want to win by reaching the bottom, but also getting a high score by destroying as many blocks as they can while doing so. They also have to make sure not to get hit by any blocks they didn't destroy falling on them, nor by any obstacles.

***End Screen:** Displays the player's score, high score, number of blocks destroyed and depth reached. Options to restart or quit the game.

# Game End Conditions
***Game ends if the player's health reaches 0.**
***Game ends if the player reaches the end of level 3.**

# Sample Concept Art

**Placeholder**