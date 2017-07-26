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
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Several balls are falling from the sky. Turn your phone left and right to guide them away from the obstacles and into the scoring zone to get the highest score you can.

#### Gameplay Mechanics
Will use xcodes built in physics engine.
Balls will be able to bounce and are affected by gravity.
CoreMotion will be used to control left and right movement.

#### Level Design
Balls spawn in from top and fall.
Obstacle zone in middle.
Points zone in bottom.
On top left is balls remaining and player score.

[Back to top ^](#)

---

### Technical

#### Scenes
* Title scene
* Tutorial scene. (forced to enter first time)
  * Tutorials are simple levels that each introduce a new mechanic.
* Game Scene

#### Controls/Input
Use gyroscopics to move balls left and right.
Touch  buttons to interact with them (will use MSButtonNode)

#### Classes/SKS
* Classes
  * MSButtonNode
  * Ball
  * Obstacle
  * ScoreZone

* SKS
  * Gamescenes
    * each level own sks
  * Level select
  * BallSpawner
  * Title Screen
//LevelSel

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_. 
* construct a full paper Prototype (1 hour)
* create some simple obstacles and get balls to spawn and bounce around with control. (4 hours)
* implement and fine tune CoreMotion to control balls. (1 day)
* fine tune physics for bouncing on obstacles and timing for ball spawning. (4 hours)
* make all tutorial scenes and first level. (1 day)

#### Week 2
_finishing a playable build_ 
* Create 30 levels. (1 day)
* Smooth out gameplay (1 day)
* get scoring to work, including target score for a level (2 hours)


#### Week 3 //Finish MVP + Game center. Potentially Ship. More levels. See week 5
* implement sound effects and music (1 day)
* connect to game center API (1 day)
* implement powerups to collect during levels. (3 hours)
* ship first version to app store (goal is Thrusday)

#### Week 4 //Maybe Facebook login. Extra features + Obstacles. Polish Polish Polish (sounds, animations, music, settings). Definitely Ship
* possible connect to Facebook login. (1 day)
* implement a level select. (2 hours)
* implement variety in obstacles and balls (1 day)
* ship second version to app store (Goal is by Friday)

#### Week 5 // Update and expand for Demo Day
_starting the polish_
* polish game and take in feedback from app store reviews and from all prior user testing
* make more levels. goal is 100. 
* have game ready for demo day!

#### Week 6
_submitting to the App Store_
* Deploy app and get it on the App store!!!!
* Add easter eggs for fun
* Add more levels
* bask in glory of product (1 month, three weeks, four days, 5 hours, and 35 minutes.)

[Back to top ^](#)