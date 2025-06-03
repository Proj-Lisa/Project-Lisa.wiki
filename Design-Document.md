# Monamentum

In the 2D platformer Monamentum, players enjoy the flexibility of movement and nuanced velocity of the fairy girl Mona. A friendly, neighborhood heroine, young Mona makes rounds in her modern fantasy city to keep the amusingly incompetent quasi-Villain McMurphy out of trouble. Chief inspirations:
* Metroid
* Sonic

## Mechanix

Movement is the main heart of the game. Giving the player a freedom of movement with a low skill floor, but high skill ceiling be the source of engagement of the game.

### Controls
* Move Left: A / LEFT
* Move Right: D / RIGHT
* Jump: SPACE
* Slide: S / DOWN
>  While Idle, hold for Mona to instead look down (eg, camera pans down)
* Dash: W / UP
>  While Idle, hold for Mona to instead look up (eg, camera pans up)
>> Tap for taunt...?!

**Settings**

Stretch goal: remap controls via Start or Pause menu
* WASD / Arrows
> Extra Stretch: Camera controls are the other pair
* Swap Jump and Dash
* Remove Camera controls for ASWD and Arrows active at once
> Default Setting
>> Code: Disable paired key while pressed to prevent input bugs

### Running
**Acceleration**: Mona is swift and responsive but needs help getting to max speed
* From rest and changing direction: Quick
* Increasing speed: Slow
* Max Speed: Mona constantly accelerates towards a normal max, but has no limit. After surpassing her limit with boosts, she slows down to her unaided max speed.
* Release Input: Mona should slow down, not stop moving

**Terrain changes**: Mona gains speed going down, but needs help getting over higher obstacles.
* Declines: Mona gains speed running downhill
* Ramps: Mona loses speed running uphill. Completing objectives will help line up speed boosts to advance (see Game Loop)

**Falling**: Mona cannot fly, so she still has limited options in the air.
* Fall damage: None
* Aerial control: Minimal
* Fall speed: Fast
* Tumble: If Mona Slides upon landing, she conserves some speed (more from greater heights)

### Jumping
**Default**: Mona's initial jump is fast and responsive, but not high on its own. Mona must combine and time elements to get verticality.
* Hangtime: The greater her speed, the longer Mona stays at the max height of her jump

**Input Combos**: Slide and Dash affect Jump.
* Long: [Dash] + [Jump] = Mona jumps with much greater horizontal distance
* High: [Slide] + [Jump] = Mona jumps with much greater vertical height

**Sweetspot Ramp Jump**: If Mona jumps at the end of a ramp, she gains a boost (see Sweetspot Ramp Slide)
* Default is ramp's angle
* Long: straight out
* High: straight up

**Wall**: If Mona Sweetspot Jumps on a wall, she reverses direction and gains a reduced distance jump
* Long-Wall Jump: greater horizontal distance than a normal Wall Jump
> States: (1) Mona slips slowly down the wall while sliding. (2) If Mona does not jump, she slips faster before (3) falling off.
* High-Wall Jump: greater vertical distance than a normal Wall Jump
> States: (1) Mona does not slip hanging to the wall. However, Mona (1) quickly loses height in her jump (reduced to none) and (2) falls off soon.

### Slide
**Maximize speed increase down declines**: Primary use is to increase speed, when used on declines.
* If used up a ramp, speed decreases quickly to a standstill.
* Tumble (see Falling)

**Sweetspot Ramp Drop**: If Mona times a slide at the end of a ramp, she swings down with a speed boost (see Sweetspot Ramp Jump)
* Early: slows down the most and turns trajectory down
* Perfect: fastest with a down-and-forward angle
* Late: minimal effect

**Dive**: holding in the air = faster acceleration
(does not auto-tumble)

**Contextual Inputs**
* Grab: passing by certain environment objects (such as swinging off a pole)
* Attack: if into targets at speed

> While Sliding, Mona cannot Dash

### Dash
Air:

**Contextual Inputs**
* Vault: passing over environment edges/objects (such as boosting over an edge, like a sweetspot tumble)
* Dodge: if right when hit by an attack

> While Dashing, Mona cannot Slide

### Camera
auto-adjusts, pulls out and leads with more speed
action enhancer

# Game Loop
Explore > Get Faster > Advance

## Missions
Levels wrap so Mona can free run. When the player wants to advance, Mona finds quest-giving townsfolk.
Missions come in two varieties: (1) fetch and (2) time trial. Mona also competes against the clock against McMurphy, who eventually bumbles his way into trouble after a generous amount of time has passed.
Semi-open world, micro level design.

### Outline
* Mona talks to townsfolk to spawn MacGuffins (whatever quest items they need)
* Collect MacGuffins to complete missions
* Complete missions to spawn boost orbs and change level layouts
* Completing a minimum amount of missions means enough orbs and level changes provide Mona enough speed to leave the level and advance
> example: Mona goes to crowded coffee shop -> Collect 3 coffee ingredients -> line goes down, no longer blocks stairs -> Mona can access a different floor, but still needs to complete another mission to spawn boost orbs there

### Fetch Quest
MacGuffins scattered
level platforming challenge
micro level design

### Time Trials
faster than McMurphy
deliver da pizza
speed challenge

### Compete with McMurphy
- Macguffin scattered
- Micro level design
- Ending Tied to mini objective
- One main objective that requires min collectibles
- smaller objectives scattered around which requires the same collectibles
(Connecting highway + Speed limits)?

### Get Faster
**Orbs**: collection increases speed
* Positioning
* Respawn
* Quantity
* Help Score

**Reward**: depends on the region
* May need orbs to spawn in a certain order, regardless of which mission Mona completes first, in order to access certain areas
* Orbs may be relevant to the mission, such as spawning around challenges near the helped townsperson only
* Or easier levels may just spawn all in the same places, but stacking missions stacks their density for greater speed gains everywhere

### Advance
Level changes
* Physically cannot leave an area without completing a mission
Combinations
* Best result possible only with all missions completed

Reward
* Clearly advantageous start for next level
* Score bonus

### Endgame
Mona runs around each block. When she advances, she moves to a new region. Eventually, she runs around her whole neighborhood.
* Connecting highway

What happens to McMurphy?
* Each puzzle:
* Each level:

Ending tied to completed objectives (a la Metroid)

# World Design

## Game States
Mona completes levels within a region, divided by cutscenes with score tallies to track progress and advance the narrative.
Launch Intro Cutscene -> Main Menu

### Main Menu
**Start**: begin a new game

**Settings**: change controls
> later Save States would mandate additional file options here

> Difficulty?: Easier = bigger sweetspots but smaller speed boosts

## Levels

Fairy Glade (start)
Victorian Historic District
Business Mall
Wizard Tower (crazy geezer on the block)

###Repeatable Scenes (for modular level design)
**Coffee Shop**
* Fetch: coffee beans (or other food)
* Where: earth, plants (horizontal navigation)
* Level Effect: waiting line retracts, such as to reveal stairs

**Library** (or other Government building)
* Fetch: overdue books/fees/votes
* Where: townsfolk, house windows (vertical navigation, such as wall jumps)
* Level Effect: ++speed boosts (town cheering/orbs)

**Energy Station**
* Fetch: Super Orbs
* Where: floating high (jump puzzles)
* Level Effect: turns on railcar, electrifies wires for boost, anything powered (also slightly higher orbs)

**Cat Lover**
* Fetch: Cats (grab puzzles)
* Where: in high places like trees and roofs
* Level Effect: person moves off a switch, from in front of a door, unblocks some interactable

**Cleaners**
* Fetch: Trash (slide puzzles)
* Where: in low places, such as underneath obstacles
* Level Effect: ++speed boosts around (physical)

## Enemies
- Villain: le bowser (Set us up the bomb) (race for macguffin)
- Art idea - (temp) Peppa the pig with swag

## Objects
**Obstacles**
* Vines: slide under
* Cars: jump over
* Wind: dash through

**Boosts**
* Fairy Sparkles: default boost aesthetic
* Wind Slips: prolongs hangtime in the air / greater aerial control in given direction
* Electric sparks on wires: slide on
* Flagpole: dash to swing up and off
* Mushroom Spring: dash upon abrupt stop to quickly reverse direction at same speed (negate same directional input for a few frames)
* Trampoline: Jump on (timed sweetspot or deadspot)

# Art Direction

**Specs**
Base Sprite Dimensions: 32px square
Mona: 64px tall

## Theme
- Modern Elements + Fantasy

## Setting
- Wizard City

### Parallax World VFX
Extreme Background: single image
Background VFX: glowing lanterns, fireflies, etc.
Foreground leaves, lampposts, fairies flying

## Mona States
Moving Mona is our key hook, so the animations should reinforce speed and fluidity, reward combinations in different settings.
> this section includes player controls, not cutscenes

Blocking > Tweens > Polish

### V1 Basic Blocking
1. Idle
2. Run
3. Jump
4. Fall

### V2 Primary Blocking + Run State Tweens
**Final Commands**
1. Slide-Ground
2. Slide-Air (Dive)
3. Dash-Ground
4. Dash-Air

**Primary Maneuvers**
1. Long Jump
2. High Jump
3. Wall Jump

**Run Polish**
1. Start Running
2. Run Faster
3. Top Speed
4. Exceeding Top Speed

### V3 Hair!
completed in tandem with animations as added? part of Tween stage?
> Code: opposite Velocity

> Code: color change, though any gradients must be part of the art

### V4 Quest + All Commands
**Quest**
1. Mona waves to a quest-giving townsfolk
2. Mona spins into a running stance with a grin: she's on it
3. Mona dance-jumps with a big smile upon completing the quest (huzzah!)

* Camera punches in to show her in higher-rez for greater satisfaction and engagement?!

(see Quest Variation Ideas)

**Actions** in priority order:
1. Tumble
2. Dive
3. Vault
4. Grab->ThrowSmallerObject (forward somersault/ballerina spin)
5. Grab->SwingOffLargerObject (backward ...sault(?)/flying)
6. AbruptStop (such as running into wall)
7. Come2Stop (such as holding Slide too long)
8. Hangtime: like a dolphin jumping out of water, graceful, a fairy glide before falling
> Future Version Stretch: Variations for Terrain, such as running up steep hills or sliding down chutes

### Vn
All Commands > All Interactions > Quest Polish and Variations > Transitional Frames (+code) > Any Easter Eggs (Taunt, unique townsfolk, etc.)

Quest Variation Ideas

**Receive Quest**
1. Wave hi
2. Look closely and curiously
3. Leans with an ear out from under her hair
4. Ponders for inner thought bubble

**Start Quest**
1. Thumbs up to towny
2. Holds face in happy hands
3. Look of surprise and understanding
4. Eureka! finger snap

**Complete Quest**
1. Two thumbs up + nod
2. Hugs herself on her tiptoes
3. Fulfilled and warm lean/curtsy
4. Hyped Jump + Spin


Blocking > Tweens > Polish

## Narrative
In this modern wizard city, fairies and other spiritual beings help wizards build up the town.

### Backstory Leading up to Game Start

Though a fairy, Mona is not assigned to anyone. But she yearns to help, so she makes busy helping around her neighborhood. 

### Key Characters
1. Mona
 - Traits:
   a. She is a gambling addict.
   b. She hates the color magenta (which is also the color of her hair).
   c. 
2. McMurphy

### Minor Characters
1. Mona's GranPappy

### Quest Givers
1. Shop owner

### Townsfolk
1. Crowds who cheer

### Cutscenes
For demo purposes, these sequences can be single frames to signify game state changes.
Aim for Launch Intro and Region 1 Complete for demo to signify the beginning and end, at least.
1. Launch Intro: In our world setting, here's our protagonist: Title drop.
2. Region 1 Start: Welcome to the neighborhood. Let's go!
3. Region 1 Complete: Yeah! Score tallies as Mona runs down the street. On to the next block.

/shot down \/

### Endings
**Base Game**: Mona tries to complete levels before McMurphy can mess them up.
* 0% Bad Ending: McMurphy ruins everything, and the neighborhood falls into chaos. McMurphy's sad: he didn't mean to!
* Good Ending: Mona keeps McMurphy out of serious trouble. Her town does not feel much better off though, and McMurphy seems encouraged to keep going.
* 100% Better Ending: Mona gets assigned to McMurphy as his spirit > Credits Roll > Unlock Spirit Run

> no way our demo includes these states

**Spirit Run**: Mona helps McMurphy, so he does not mess anything up.
* 0% Bad Ending
* Good Ending
* 100% Best Ending: McMurphy saves the day thanks to his trusty fairy, Mona. Teamwork victory screen. > Credits Roll > Unlock Free Run

**Free Run**: All levels are connected without McMurphy timing out levels.
> some version of this should exist earlier, for Practice

## Engine
### Godot
(Elaborate more about godot and how to set it up! - Sarthak)

## 06/03 Minutes
# Character
- Radiant glow the same behind every big collectable (fetch them and bring it back to the quest bringer)
- Pickups can be different for each level (for eg. coffee for 1 and batteries for the second)
- Major Collectables: Coffee, batteries, cat, cards, etc.
- Pickups: Orbs for mona to speed up.