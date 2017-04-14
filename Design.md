
# Design Page Content

* ### [Weapons](https://github.com/Soniaremacha/VentoAureo/wiki/Design#shoot-power-ups-1)

    *  [Shoot Power Ups](https://github.com/Soniaremacha/VentoAureo/wiki/Design#shoot-power-ups-1)
    *  [Missil Power Ups](https://github.com/Soniaremacha/VentoAureo/wiki/Design#missil-power-ups-1)
    *  [Bombs](https://github.com/Soniaremacha/VentoAureo/wiki/Design#bombs-1)

* ### [Items](https://github.com/Soniaremacha/VentoAureo/wiki/Design#items-1)

* ### [Enemies](https://github.com/Soniaremacha/VentoAureo/wiki/Design#enemies-1)

    * [Stage 1](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-1)
    * [Stage 2](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-2)
    * [Stage 3](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-3)
    * [Stage 4](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-4)
    * [Stage 5](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-5)
    * [Stage 6](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-6)
    * [Stage 7](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-7)
    * [Stage 8](https://github.com/Soniaremacha/VentoAureo/wiki/Design#stage-8)


* ### [Bosses](https://github.com/Soniaremacha/VentoAureo/wiki/Design#bosses-1)

* ### [Controls](https://github.com/Soniaremacha/VentoAureo/wiki/Design#controls-1)

* ### [Narrative and Physical Layout](https://github.com/Soniaremacha/VentoAureo/wiki/Design#narrative-and-physical-layout-1)

* ### [Difficulty of Raiden](https://github.com/Soniaremacha/VentoAureo/wiki/Design#difficulty-of-raiden-1)

------------------------------

# Shoot Power Up’s

The basic attack is one shot that move vertically. The sprite is like 2 yellow bullets, but inGame they are 1 single shoot (From now on, this will be the level 0 of shoot Power).

*Basic Power up’s*: There are 2 basic power up’s, the Vulcan and the Laser. Independent of the active at the moment, the player have a level of power Up, and every time you get a Power-Up,if the power up is the same color, the level increases by 1, but if you take the other colour Power-Up, it maintains the level, changing the Power-Up, and then you have the power Up power at the level you have. When you die you lose all levels. Example, if you take 2 red’s power Up, and then 1 blue, you will have the blue power Up at level 2. If you arrive at maximum level, you’ll get extra points for each power Up you take (it will be explained at “items”).

When a power Up box appear it will do a circular movement until you take it. If you wait to take it, it will change the color (inGame 7 blinks, at game original processor velocity 4 seconds).

## Vulcan Power-Up

![](http://piskel-imgstore-b.appspot.com/img/d2ddb891-119d-11e7-ade0-f13d9560dd58.gif)

Being the starting Power-Up, Vulcan bullets are great against large groups of enemies, but they have a disadvantage in accuracy.

| Level | Direction | Bullets | Image |
|-----------|-----------|----------|-----------|
|  Vulcan 1  | Vertical direction     | 1 group of 2 bullets   | ![](http://piskel-imgstore-b.appspot.com/img/3ccee5e1-11ac-11e7-9ed0-f13d9560dd58.gif)  |
|  Vulcan 2  | Vertical direction     | 2 groups of 2 bullets  | ![](http://piskel-imgstore-b.appspot.com/img/2815c178-11ac-11e7-a6d3-f13d9560dd58.gif)  |
|  Vulcan 3  | Angle of 30º direction | 3 groups of 2 bullets  | ![](http://piskel-imgstore-b.appspot.com/img/0c6a6668-11ac-11e7-b0c2-f13d9560dd58.gif)  |
|  Vulcan 4  | Angle of 30º direction | 3 groups of 3 bullets  | ![](http://piskel-imgstore-b.appspot.com/img/f4178a3a-11ab-11e7-8f56-f13d9560dd58.gif)  |
|  Vulcan 5  | Angle of 35º and 5º direction | 5 groups of 2 bullets | ![](http://piskel-imgstore-b.appspot.com/img/d62ac854-11ab-11e7-9546-f13d9560dd58.gif)  |
|  Vulcan 6  | Angle of 35º and 5º direction | 5 groups of 3 bullets | ![](http://piskel-imgstore-b.appspot.com/img/ae842317-11ab-11e7-89bb-f13d9560dd58.gif)  |
|  Vulcan 7  | Angle of 35º and 5º direction | 5 groups of 4 bullets | ![](http://piskel-imgstore-b.appspot.com/img/56673e40-11ab-11e7-b7e3-f13d9560dd58.gif) |
|  Vulcan 8  | Angle of 35º, 15º and 5º direction | 7 groups of 4 bullets |![](http://piskel-imgstore-b.appspot.com/img/35886ce3-11ab-11e7-9111-f13d9560dd58.gif) |


## Laser Power-Up

![](http://piskel-imgstore-b.appspot.com/img/847264fa-119e-11e7-92d1-f13d9560dd58.gif)

The Laser Power-Up is strong against solo enemies, like bosses. Because they always aim vertically, the player needs to dodge faster to defeat the foes. 

 * 1 Laser bullet = 2 Vulcan bullets

| Level | Direction | Lasers | Image |
|-----------|-----------|----------|-----------|
| Laser 1 | Vertical direction | 2 Shots of 1 Thin Laser | ![](http://piskel-imgstore-b.appspot.com/img/f963bdcf-11b0-11e7-959f-711655962e72.gif)  |
| Laser 2 | Vertical direction | 5 Shots of 1 Thin Laser | ![](http://piskel-imgstore-b.appspot.com/img/f963bdcf-11b0-11e7-959f-711655962e72.gif)   |
| Laser 3 | Vertical direction | 5 Shots of 2 Medium Lasers | ![](http://piskel-imgstore-b.appspot.com/img/1dad22f8-11b1-11e7-a09b-711655962e72.gif)  |
| Laser 4 | Vertical direction | 2 Shots of 3 Medium Lasers, then 3 shots of 2 Medium Lasers | ![](http://piskel-imgstore-b.appspot.com/img/3a723b6e-11b1-11e7-83f3-711655962e72.gif)  |
| Laser 5 | Vertical direction | 5 Shots of 3 Medium Lasers | ![](http://piskel-imgstore-b.appspot.com/img/50618323-11b1-11e7-bda6-711655962e72.gif)  |
| Laser 6 | Vertical direction | 2 Shots of 4 Wide Lasers, then 3 Shots of 3 Medium Lasers | ![](http://piskel-imgstore-b.appspot.com/img/88b3ad23-11b1-11e7-9e52-711655962e72.gif)  |
| Laser 7 | Vertical direction | 5 Shots of 4 Wide Lasers | ![](http://piskel-imgstore-b.appspot.com/img/9f634994-11b1-11e7-bbc0-711655962e72.gif)  |
| Laser 8 | Vertical direction | 5 Shots of Short Laser Beam | ![](http://piskel-imgstore-b.appspot.com/img/b470d75c-11b1-11e7-b218-711655962e72.gif)  |
| Laser 9 | Vertical direction | 5 Shots of Large Laser Beam | ![](http://piskel-imgstore-b.appspot.com/img/c7df6482-11b1-11e7-8fb4-711655962e72.gif)  |


# Missil Power Up's

It has 3 levels of power (level 0 is when you dont have missils). It is used along the normal shoot, with a larger cooldown (4 seconds aprox in normal CPU speed). Like Vulcan and Laser Power-Ups, if you change the type of missil, you mantain the level of it, and if you obtain the same Missil Power-Up you had, its level of power increases.

## Nuclear Missil

![](http://piskel-imgstore-b.appspot.com/img/dc28cd2e-1238-11e7-9a07-eb75370319df.gif)


The Nuclear Missil is represented with a yellow "M". These missils explode at impact with an enemy, making area damage.
You can shoot 2 times before the cooldown restarts.


| Level | Direction | Missil | Image |
|-----------|-----------|----------|-----------|
| Nuclear 1 | Vertical, then 5º | 2 Little Missils | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_70.png)  |
| Nuclear 2 | 1 Vertical, 2 Cross in 5º | 1 Medium Missil, then 2 Medium Missils crossed | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_71.png)   |
| Nuclear 3 | 2 Cross in 5º, 2 Cross in 10º | 2 Medium Missils crossed (5º), then 2 Medium Missils (10º) crossed | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_71.png)  |


## Homing Missil

![](http://piskel-imgstore-b.appspot.com/img/422faba3-1239-11e7-9995-eb75370319df.gif)

The Homing Missil is represented with a green "H". This missil follows automatically the enemies.
You can shoot 2 times before the cooldown restarts.

| Level | Direction | Missil | Image |
|-----------|-----------|----------|-----------|
| Homing 1 | Always aimed at foe (Limited aiming path) | 2 Little Missils | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_67.png)  |
| Homing 2 | Always aimed at foe (Better aiming path) | 3 Fast Medium Missils | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_66.png)   |
| Homing 3 | Always aimed at foe (Great aiming path) | 4 Fast Large Missils | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Images/Design%20Images/PowerUps/Screenshot_65.png)  |


# Bombs


![](http://piskel-imgstore-b.appspot.com/img/19920291-123f-11e7-bfbb-eb75370319df.gif)

At the start of the game you have 3 Bombs, but you can take up to 7 bombs. If you take more than 7, you will receive extra points (5000). Finishing the game, for each bomb you have, you'll receive 1000 extra points.

The explosion needs 3 seconds to be shot, and it has a 4 second explosion effect. You can see the area of explosion.The bombs makes a total of 30 points (counting the 4 seconds of explosion).

You can shoot a second bomb when the effect of the first has finished (final of the explosion animation). The bomb affects all units, flying and terreststral units, and can destroy the enemy bullets too.


# Items

| Item | Image | Information | Points Given |
|-----------|-----------|----------|-----------|
| **Medals** | ![](http://piskel-imgstore-b.appspot.com/img/5d986c97-124b-11e7-8b61-eb75370319df.gif) | Inside Boxes or on the floor | 500 |
| **Extra Shoot Power-Up** | ![](http://piskel-imgstore-b.appspot.com/img/847264fa-119e-11e7-92d1-f13d9560dd58.gif) | _Only on Maximum Level_ | 5000 |
| **Extra Missil Power-Up** | ![](http://piskel-imgstore-b.appspot.com/img/422faba3-1239-11e7-9995-eb75370319df.gif) | _Only on Maximum Level_ | 5000 |
| **Fairy** | ![](http://piskel-imgstore-b.appspot.com/img/57b6aa5c-124a-11e7-816f-eb75370319df.gif) | _Only if you have lost lives_ --> Gives an extra life | 10000 |
| **Blue Dragon** | ![](http://piskel-imgstore-b.appspot.com/img/9c88f20f-124b-11e7-89a4-eb75370319df.gif) | Inside Boxes or on the floor | 3000 |
| **Perfect Power-Up** | ![](http://piskel-imgstore-b.appspot.com/img/31bf218f-1249-11e7-84af-eb75370319df.gif) | Increase to Maximum Shoot Power-Up (_Only on Maximum Level_) | 10000 |
| **1Up** | ![](http://piskel-imgstore-b.appspot.com/img/98609c7d-1248-11e7-ad61-eb75370319df.gif) | Gives an extra life | 0 |

------------------------------------------------------------------------------------------------------

# Enemies

The enemies are explained in order of appearance by stages (_NOTE: The names aren’t real, we called them that way to recognize them on code_).

To measure the health points of the units we used the Basic Shot as reference.

* 1 Basic Shot = 1 Hit

Of course, the number of hits to defeat enemies are reduced when you gets more Power-Ups.


## Stage 1

| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #1 | Light Shooter | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Light%20shooter.png)  | They appear flying fast to situate close to the player, then shoot a single bullet and go away. | 130 | 1 |
| #2 | Bonus Plane   |  ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Bonus%20Airship.jpg) | It’s an arrow shaped plane which shoots three bullets at once with an arc shape. If the player manages to destroy it, the plane will drop a powerup. | 480 | 17 |
| #3 | Tank          | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Tank%20m.png)  | The tanks are obviously ground enemies but this does not  have any particular effect they can be wiped out the same way as the other enemies. They move with a defined route in the ground which makes sense with the physical layout. They shoot sporadically and with not much cadence, but won’t stop shooting until they are killed or the player advances in the level. Tanks won’t kill the player upon contact, as they are supposed to be on the ground while the player is flying.| 130 | 2 - 3 |
| #4 | Medium Shooter| ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Medium%20shooter.png)  | They are way bigger than the light shooters, and shoot two rows of bullets every few seconds. If the player ignores them, they will disappear and appear from behind. If they are ignored once again they won’t appear anymore.| 480 | 21 |
| #5 | Mega Tank     | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Mega%20Tank%20m.png)  | They move just in one direction, and perform circular bursts of bullets every 2 seconds. If the player ignores them, they will disappear from behind. If the player collides with them, nothing will happen, as they are supposed to be in the ground. | 1120 | 30 |
| #6 | Turret        | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Turret.png)  | They act like tanks but don’t move at any time. This turrets have an animation to aim in almost all the directions possible in the game. | 180 | 4 |
| #7 | Heavy Shooter | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Heavy%20Shooter.png)  | They are as big as medium shooters, but deliver a way bigger burst. They shoot double rows of bullets which can be destroyed by the player ones. If the player ignores them, they will remain in the screen until the final boss is killed. | 480 | 30 |
| #8 | Mine          | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%201/Mine.png)  | They remain in the middle of the screen, and if they are killed or explode by themselves, they will deliver a circular bullet attack.| 180 | 4 |


## Stage 2

Non-Original Stage enemies:

* Tank (_With different palette_)
* Bonus Airship
* Mega Tank
* Medium Shooter


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #9  | Light Shooter Kamikaze | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Light%20Shooter%20Kamizaze.png) | These enemies don't attack the player with bullets as the other ones do, instead they will go against the player directly destroying themselves in the act. | | |
| #10 | Train                  | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Train.png) | Although it’s not an enemy, this little train can be destroyed as part of the environment. We can see it passing in some parts during stage 2. | | |
| #11 | Ship                   | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Ship.png) | This ships have basic movement and shoot simple bullets as the tanks and other ground enemies  collision with the player does not exist. They drop a atack bonus when they die. | 340 | 13 |
| #12 | Ship Tank              | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Ship%20Tank.png) | They are like normal tanks but travel by water. They are in the ground so won’t kill the enemy upon contact. They give 150 points when killed. | 150 | |
| #13 | Long Mega Tank         | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Long%20Megatank.png) | One of the toughest normal enemies in the game due to their aggressive shooting pattern . They are killed with 120 hits and give 880 points. | 880 | 120 |
| #14 | Kamikaze               | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%202/Kamikaze.png) | Is a light plane, which simply goes straight to the player and kills him upon contact. If the player ignores them, they disappear from behind. They are killed with 1 hit and give 130 points. | 130 | 1 |


## Stage 3

Non-Original Stage enemies:

* Tank
* Light Shooter
* Bonus Plane


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #15 | V-Tank                 | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%203/V%20Tank.png) | As a ground enemy they do not kill the player on contact. They shoot a v like pattern almost every second  and they can only move in one direction. | 600 | 6 |
| #16 | In-Out Turret          | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%203/In-Out%20Turret.png) | This turrets appear from a gate and shoot one single bullet and then they hide again, the player can shoot this kind of towers no matter they are outside or hidden. | 300 | 16 |
| #17 | Ship In-Out            | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%203/Ship%20In-Out%20Turret.png) | This ships contain several turrets like the ones described before and move very slowly a quick way of destroying the enemy is hitting the “box” in the middle of it and sinks the ship killing both In-Out-Turrets. | 700 | 24 |
| #18 | Heavy Turret           | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%203/Heavy%20turret.png) | Althought they are similar to the other turrets the bullets this turret shoots are way bigger than the ones in the first levels they are also considered as ground enemies so the player will receive no harm. | 200 | 4 |
| #19 | Medium Shotgun Shooter | ![]() | They are similar in size and form  to medium shooters the same sprite is used for both of them but resist more and shoot triple bullets by both wings every second. | 600 | 50 |
| #20 | Medium Ship            | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%203/Medium%20Ship.png) | They are rectangular shaped ships with a turret in the middle that goes in and out. The turret shoots 8 individual bullets that go towards the player with a very fast cadence every time they go out. Then goes in again and repeats. The time between going in and out is 2 seconds. It only moves vertically. The player is not killed by collision with them, as they are not in the air. | 600 | 45 |


## Stage 4

Non-Original Stage enemies:

* Bonus Plane
* Mine


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #21 | Heavy Disk Turret    | ![]() | They are shooting constantly but their bullets can be destroyed. | 180 | 4 |
| #22 | Long Tank            | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%204/Long%20Tank.png) | They shoot 2 bullets from different positions  and they can move only on the X and Y axis. As a ground enemy no lethal damage is taken. | 1080 | 40 |
| #23 | Desert Kamikaze      | ![]() | They act the same way as a normal kamikazes but have different sprites. | 130 | 1 |
| #24 | Little In-Out Turret | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%204/Litlle%20In%20Out%20Turret.png) | It’s a kind of tower smaller than usual they shoot one bullet and they hide again. They can be shot whether they are in or out. | 280 | 4 |
| #25 | Light Double Shooter | ![]() | Small sized planes that throw V sized rows of bullets every second. | 440 | 25 |
| #26 | Multiple Turret Tank | ![]() | They have one static turret in each corner another one that moves up and down in the middle that shoots V shaped rows of bullets.  Static turrets are normally covered, but every 3 seconds they are uncovered and two of them shoot rows of bullets towards the player. They move vertically through rails. The player is not killed by collision with them, as they are not in the air.| 3000 | 200 |


## Stage 5

Non-Original Stage enemies:

* Bonus Plane
* V-Tank
* Long Mega Tank


Remade enemies:
* _Orange Light Shooter_: Stays more time near the player.
* _Silver Heavy Shooter_: Shoots non-destructible bullets.



| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #27 | Train Tank            | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%205/Train%20Tank.png) | They are tanks that follow rails and have “In out turrets”, that come out every 3 seconds and shot 4 individual bullets that go straight to the player with a high cadence. The player is not killed by collision with them, as they are not in the air. | 740 | 10 |
| #28 | Diamond Plane         | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%205/Diamond%20Plane.png) | They are diamond shaped planes that drop a bonus when killed. They throw two rows of bullets towards the player from each wing. | 480 | 40 |
| #29 | Destroyable Shot Tank | ![]() | They act like tanks and have the same life but shoot bullets that can be destroyed. The player is not killed by collision with them, as they are not in the air.| 180 | 4 |



## Stage 6

Non-Original Stage enemies:

* Heavy Turret
* Bonus Plane
* V-Tank
* Diamond Plane


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #30 | Asteroid              | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%206/Asteroid.png) | It has a vertical direction to the bottom of the screen. It can collide with you (duh). | 400 | 3 |
| #31 | Light Shooter Lateral | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%206/Light%20Shooter%20lateral.png) | This ships always appear from the sides of the screen shooting only one bullet . | 200 | |
| #32 | Heavy Orange Airship  | ![]() | It comes from the bottom of the screen. Its big and slow. It has 2 attacks, the 1st one, that deploy 4 bombs (first 2 and 0,5 seconds after 2 more), and a second attack, that shoots bullets horizontally, the middle one has the player direction, but it’s the last to be shoot. Every 2,5 seconds it uses another bomb attack, and after 4 bombs atacks scape from the top of the screen. After the bomb attack comes the normal bullet attack. | 4000 | 140 |


## Stage 7

Non-Original Stage enemies:

* Bonus Plane
* Tank
* Heavy Turret
* Long Tank
* Mega Tank
* Diamond Plane
* V-Tank
* _Silver Heavy Shooter_


Remade enemies:

* _Straight Light Shooter Kamikaze_: They cross the screen in a straight line and shoot the player once before disappearing.


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #33 | 4 Way Propelled Plane | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%207/4%20Way%20Propelled.png) | They are more or less as big “medium shooters” and shoot 4 individual shots towards the player every two seconds from their “in-out turrets”. | 2000 | 40 |
| #34 | Spider Turret         | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%207/Spider%20Turret.png) | They are “In-out turrets” that follow a tube segment of the map. They are under the tube while moving and go above to shoot a single bullet. | 250 | 4 |




## Stage 8:


| Number | Enemy | Image | Info | Points | Hits |
| ----- | ----- | ----- | ---- | ------- | ---- |
| #35 | Hard Light Shooter | ![]() | It shoots a bullet to you every second. When it enters the screen, it starts shooting  after a delay of 3 seconds. Every 4-5 bullets it stop shooting one second. | 150 | 1 |
| #36 | Large Canon        | ![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Enemies/Stage%208/Large%20Cannon.png) | It shoots every 3 seconds, 5 bullets, with a fixed direction. Once it stops it doesn’t move again until destroyed. | 1200 | 25 |


---------------------------------------------------------------------------------------------------------

# Bosses

At the end of a Stage, you will encounter a big boss or two. Some of them have a special strategy to defeat them.


## Boss 1 “Desert Spider”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss1.png)

The First boss battle consists of two big tanks that shoot bullets from their left, right, down-left and down-right positions. The first one appears from a platform underground while the other one is already in the field waiting for the player although their color is diferent they both have the same attacks and life and both give the same punctuation like the other ground enemies they do not kill the player when they collide They are killed with 155 hits and give 9660


## Boss 2 “Flying Fox”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%202.png)

First, he shoots a normal pattern  of bullets while you still can’t see the enemy.  In the  first phase of the fight , he shoots spread bullets in a wide line that comes from the middle, next It shoots two single shoots that appear from the sides . In the second phase of the stage his wings begin to spawn kamikazes that obviously aim for the player in this stage the player is able to destroy one of the wings in order to reduce the enemy offensive power The centre canon can be also destroyed, reducing even more the different shoots it can use but still will shoot from the wings if the player hasn’t destroyed them previously. When all three parts(both wings and centre canon) have been destroyed Wings and the central turret are destroyed with 30 hits. Wings give 730 points each one and the central turret 1100 points. The ship itself dies with 420 shots, and gives 29000 points. Even thought it’s a flying enemy it does not destroy the player if direct  contact is made.  



## Boss 3 “Phalanx MK-III” 

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%203.png)

It consists of a giant ship with several turrets. The  8 turrets from the front of the ship are turrets that go in and out and shoot double bullets every time they come out they go in and out every second. You can’t shoot them when they are in. They die with 15 bullets and give 500 points. Behind those turrets, in the middle of the ship, there is one big turret that shoots more  shaped rows of  bullets, and behind this one, in the left and right of the ship there are turrets that go in and out and shoot circular pattern  of not much bullets almost every 2  seconds. unfortunately this turrets can only be destroyed when the whole boss is finished so dealing with them can be complicated. We can say that the middle Tower of Phalanx is the “heart” of the machine, destroyed the first stage of the boss will be over. In this second phase  we face  5 cannons forming  half circle and shooting  patterns of bullets every 2 seconds. Each cannon can be destroyed individually with 30 hits and give 2000. It will take 100 more hits to the “big middle turret that shoots V shaped rows of big bullets” of the boss in order to take it down. When the boss is down will give 30000 points. An important detail is that while fighting Phalanx “minion” enemies will appear constantly



## Boss 4 “Gijido” 

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%204.png)

This boss is a combination of different turrets . There are some moving turrets at left and right that go in and out and shoot every 2 seconds rows of 3 bullets towards the player (130 bullets are needed  to kill each of them and they give both 1780 points) and it’s also formed from  a big structure that moves up and down with: 2 frontal turrets that shot double rows of destructible projectiles every 2 secondsthis turrets can not be eliminated the center left and right turrets can shoot 4 single shoots in cross shape every 2 seconds(20 bullets are needed to kill them and each one gives 3500 points). Behind those, there are 2 more turrets that shot 3 single shots in arc shape towards the player every 2 seconds (they can’t be destroyed). In the middle of the  structure there is a shooting point. It takes 150 bullets to destroy it. Once you destroy it, a turret comes out and shoot multiple arc shaped bursts of bullets that can be shot down, left or right. The ones that are thrown down are slightly different and harder to doge. It takes 150 more bullets to kill that big turret. If that big turret is eliminated all the remaining turrets will be destroyed finishing the stage and ending Gijido once and for all, the points in reward from eliminating Gijido are 30000 points.



## Boss 5 “Land Crown”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%205.png)

It is a big tank which has 3 parts at first that shoot individually. The side wings have two “In-out turrets” each one. Each turret performs a double shot every time they come out, and the come out every second. You can shoot them whether they are in or out. The wings are killed with 60 shots each one, and once they are killed they give 540 points, each wing is substituted by an “In-out turret” that shoots triple arc shaped bursts every 2 seconds. They are destroyed only when the whole boss is destroyed. The central part is the core of the boss, once it is destroyed, the boss fight ends. It consists of a central turret that shots single bullets every second and 2 in and out turrets in the side that shoot individual bullets every time they come out, and they come out every 2 seconds. It takes 300 hits to destroy the core, and it gives 39880 points. Aside from this, the boss spawns two individual enemies that move by themselves and shoot circular bursts every two seconds. They are killed with 60 hits and give 2060 points. No boss kills the player upon contact.



## Boss 6 ”Guardian”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%206.png)

This boss consists of two structures with heads on the side they first attack consists of a normal shoot only when the player attacks the bullet patterns become more aggressive, when damaged it shoots a circular pattern of bullets aiming for the positions of the player before the attack started. Both of them give 2500 points when eliminated and have 100 life points



## Boss 7 “Antonov Ma-27”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%207.png)

It is a giant ship that has 2 “In-out turrets” in the left and another 2 in the right. They shoot every time they go out, and they go out every 2 seconds and shoot bursts of 3 bullets with no specific pattern so this makes it difficult to predict where to move when evading the bullets. The left turrets disappear with 10 bullets each one, and the right turrets with 100 hits each one. The boss has two “tubes” below as it can be seen in the image, and spawns “spider turrets”. There is a central turret that shots curved rows of bullets. This is the core of the boss and dies with 200 hits. If the core is destroyed the boss fight ends.
The lateral towers give 5000 points. The core of the boss give 55000 points.



## Boss 8 (Final Boss) “Doreineji Core”

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Design/Bosses/Bosses/Boss%208.png)

When you start, you find the main part, which is represents with the number 4 on the image . It starts moving forward , equipping the parts (start only with the head and equip the other parts as the fight progresses), after 15 sec The Doreineji core obtains all the gear necessary to shot at full power.
When it arrives, it has 4 lateral parts, that are symmetrically equal at the other side (8 in total), and a middle piece, that is the central part of the boss (n4).

Every phase is going to be explained next:

Phase 1: This part shoots every  second a bullet directly to the player. It has 48 life points.and gives 400 points. When one is deployed, the part 1.2, moves to the part of the first (2 seconds of movement, before that do the same), then, other part 1.2 is deployed by the part 2.

Phase 2: This part spawns the part 1 and 1.2. When a part 1 is destroyed, it deploys another. If part 2 isn’t destroyed,  it will continue deploying parts 1 and 1.2. It has 54 points of life, and gives 2500 points. When both parts 2 are destroyed, the part 4 starts moving.

Phase 3: It shoots normal bullets every 2 seconds. It has 42 points of live and the player gets 250 points once it’s destroyed. It shoots 3 bullets, the middle one goes to the player, and the other 2 go with the first one.

Phase 4: This is the principal part of the boss. You can destroy it, if you don’t destroy the parts 2. It will have the full points and only do the 1st type of attack, if you destroy the parts 2, in 8 seconds,you will  enter on the 2nd part of attack, and move forward and back, but nothing more.
The 1st attack consist in a first attack, of pre-made lineal shoots; Consist in groups of 4 bullets, that have this lineal movement (left-right, up-down, sup.Left-dow.Right, sup.Left-dow.Right, up-down, sup.Left-dow.Right, sup.Left-dow.Right, sup.Left-dow.Right, sup.Left-dow.Right).
And a seconds attack, that shoots 5 bullets in an angle of 30 degrees  in 2 lines, that pass between the player, is focused on the player, but if it doesn’t move, the player don’t receive damage.
The 2nd attack; repeats the 1st attack of the 1st group of attacks, and has a new second attack. It starts with an spiral of bullets. With time, these shoots start focusing on the player ship, and in the last part of the attack it’s like a lineal attack directly to the player.
The forth part has 675 of live; and doesn’t  give extra points for killing him.
Once The Doreinji Core is destroyed, Congratulations you beated Raiden!.


# Controls

Raiden can be played for two players, with 3 buttons and one eight way joystick.
The joystick is used to move your plane around the screen but you always shoot forward. There are 3 buttons: the White one is for start the match, the red one for shoot, and the blue and the last one for using the special attack that is a bomb.

On MAME, Raiden has the following controls:

* 1 - 1 Player
* 2 - 2 Players
* 5 - Insert Coin
* Ctrl - Player 1 Shot
* Alt - Player 1 Bomb


# Narrative and Physical Layout

![](https://github.com/Soniaremacha/VentoAureo/blob/Raiden/Wiki%20Images/Gifs/Start.gif)


* Stage 1:
We start the game watching the player aircraft taking off from an aircraft then the first stage begins fighting the first enemies in a forest and finally it ends by fighting the first boss in a deserted field.


*Stage 2:
In this stage you fly above a city which appears to be occupied by the enemy forces in this level the player fights trough the city and the devastated roads of it. Only to encounter as a second boss an airplane that slowly transforms its wings into the enemy known as kamikaze which is described later.


* Stage 3:
This stage we begin in a military camp and next the player is moved to a battle in the middle of the sea.


* Stage 4:
The stage begins in a dessert (also the OST changes) and in the an ancient temple appears.


* Stage 5:
The level basically consists in a military base with no important changes.


* Stage 6:
In level six the player goes to the same airship that appears in stage one(but this time the ship is seriously damaged) the the player is launched to space in order to get closer to the enemy main base.


* Stage 7:
Level seven begins with the player in the middle of the space and only one stage remains to face the final enemy


* Stage 8:
You start in the space, and go to the enemy base, that is like a mechanical planet. With the final boss, being part of the machine.


# Difficulty of Raiden

Raiden's difficulty resides in the vast amount of enemies that shoot a lot of bullets at you. Your goal is to dodge this bullet hell through 8 stages, every one getting harder than the other. But the difficulty doesn't consist on being faster than your foes, it's to memorize all the levels. Enemies always spawn at the same time and place, and also do the same shot pattern. In Raiden, the only random things you'll find are the Score objects, found on the floor.

Return to [Home](Home)
***
