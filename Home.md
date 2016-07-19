## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)

---

### Game Design

![Gameplay Mockup](http://i.imgur.com/OqD7VFG.png)

#### Objective
The goal of the game is to use 5 different colored blocks to win over the board. Each colored block represents one of 5 elements (Earth, Wind, Fire, Water, Life).  Each element type destroys another specific block (a 5 item version of "rock-paper-scissors").  The player wins the board by clearing enough blocks to reach a high enough score.

#### Gameplay Mechanics
The board consists of a 2D 8x8 grid where isometric blocks can be played.  On the outer edges of all four sides of the grid is a staging area where random colored blocks appear. The player swipes in four different directions (at all diagonals) to add blocks into the board.  All blocks currently on the board move one square in the direction of each swipe as well. Each of the 5 blocks corresponds with different elements that all either win or fail when played into each other (5 element version of rock paper scissors).  

#### Level Design
No levels.  Just one gameboard with randomly generated blocks.

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu
* Tutorial
* Gameboard
* Highscores
* Leaderboard
* Achievements

#### Controls/Input
The player will swipe in 1 of 4 cardinal directions (or InterCardinal directions) to play blocks

#### Classes/SKS
* Classes
  * Blocks
       * Needs to define block types, different states/potential uses, and behaviors when interacting with other blocks.
  * Grid
       * Needs to create the grid and create an object of type "Blocks" at each space on the grid.
* SKS
  * Grid
  * Block
  * Title Screen
  * HighScores
  * Leaderboard
  * Achievements

[Back to top ^](#)

---

### MVP Milestones


[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* ~~Finish GDD~~
     * ~~Add Gameplay Mockup to GDD~~
* ~~Build the Grid~~
* ~~Create the Block Objects~~
* ~~Build staging area~~
* ~~Add Block Spawning~~
* Add touch and movement mechanics
    * ~~Copy values from each row into eachother (including from the respective stage), reset the stage, and add a new block to the stage~~
    * ~~Create conditionals for changing the state~~
        * ~~Blocks at the end of the game board do not change~~
        * ~~Rock, Paper, Scissors~~
        * ~~Add rules for collection against same block~~
    * ~~Replicate swipe function to all swipe directions~~
    * ~~Make swipe function to make code more modular~~

* **~~Core Mechanics Complete~~**

#### Week 2
_finishing a playable build_
* Playtest with mechanics
* Add visual feedback
    * Add threat indicators
    * Add kill animations
* Create win & fail conditions/scoring mechanics
* **Playable MVP**

#### Week 3
* Rotate the Grid to be isoblock diamond
* Add animations

#### Week 4
* Playtest build
* Iterate on positive feedback
* Add save states
* Add Title Screen
* Add tutorial level
* Add Sound Effects/Music
* Add Highscores

#### Week 5
_starting the polish_
_submitting to the App Store_
* Add social features
    * Add Leaderboards
* Add achievements
[demo day on Saturday!]

[Back to top ^](#)