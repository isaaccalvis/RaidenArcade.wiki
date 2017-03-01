![](https://github.com/Soniaremacha/VentoAureo/blob/Images/raiden.png)
<iframe width="854" height="480" src="https://www.youtube.com/embed/3WmFXNXeQ4M" frameborder="0" allowfullscreen></iframe>
#Dificultat#

Hi ha 3 rangs de dificultat; Veteran, elite i rookie, no varien ni la intel•ligència dels enemics, ni la seva resistència ni el numero de enemics, canvien el nombre de vides del jugador.
En el mode rookie comença amb 7 vides i 3 bombes, en el mode veteran comença amb 5 vides i 3 bombes, en el mode elite comença amb 3 vides i 3 bombes.

En els 3 casos el jugador comença amb 3 bombes, així que la única variança es el nombre de vides.
La dificultat radica en que hi ha molts enemics, i hi ha saturació d’elements en la pantalla, i ha masses osties per a tant poc collider, però la dificultat no esta en ser àgil, sino en memoritzar els nivells, ja que tots els enemics estan preprogramats, i apareixen en les mateixes zones i fan les mateixes accions, la única cosa random son alguns objectes, i encara així la majoria tenen un lloc fix d’spawn.

#Shoot Power Up’s#

L’atac basic consta en 2 bales grogues, que van simètriques. Encara que siguin 2 han de colisionar alhora, es a dir, nomes que una toqui l’enemic exploten les 2. En casos com el 1er nivell de powerUp vermell passa igual, són 2 grups de 2, si nomes toca un, explota aquell grup, però l’altre pot seguir avançant.
PowerUp’s basics: hi ha 2 power ups basics, el vermell i el blau. El nivell de power up basic es conjunt, i cada cop que agafes una de les peces, independentment del color, puja un nivell, al morir es perden. El power Up s’aplica al disparar, i s’aplicarà el del últim color que hagis agafat, es a dir, si has agafat 2 vermells i un blau, se t’aplicarà el power up blau de nivell 3. En cas d’arribar al nivell màxim i agafar més items es donen punts extra.
Quan apareix, fins a que l’agafis fa un moviment circular constant.
Quan apareix un d’aquests power ups, si t’esperes un temps (ingame 7 pampallugues, o 4 segons, però això depèn de la velocitat de rellotge) canvia de color.

Cada cop que mors, si tenies mínim un nivell de power up, en deixares anar un de color random, que podràs pillar després.

*PowerUp vermell (vulcan)*: El power up vermell esta pensat per atacar enemics petits i dèbils, que apareixin en massa, per tant, fa poc mal, però te una gran dispersió. No es la millor opció pera boss’s.

_Nivell 1 de power Up_, llença dos salves paral•leles i en direcció vertical de 2 bales cada una (4 bales en total).

_Nivell 2 de power Up_, llença 3 salves en total, de 2 bales cada una. Una de les salves surt del morro i segueix verticalment, les altres 2 estan simètricament, una a cada banda del morro, amb un angles de uns 30º (m’ho he patillat una mica però ja cola). <-- Que grande ereh

_Nivell 3 de power Up_, igual que l’anterior, però dispara 3 bales per salva.

_Nivell 4 de powerUp_, 5 angles de dispar, 2 bales per salva (les 2 salves noves desviades uns 35º).

_Nivell 5 de powerUp_, com l’anterior però amb 3 bales per salva.

_Nivell 6 de powerUp_, 7 angles de dispar, cada salva te 4 bales, les salves 6-7, segueixen a les salves 2-3 en el nivell 2.

_Nivell 7 de powerUp_, 9 angles de dispar, 4 bales per salva, l’angle de dispar de les salves 8 i 9 segueix al de les 4-5 en el nivell 4.

*PowerUp blau(làser)*: El power Up fa més mal que el vermell, però no te tanta dispersió, per tant, es mes útil contra bosses o enemics pesats i menys contra grans grups de enemics petits. Una bala blaba equival a 2 bales normals. Tenen mes velocitat.

_Nivell 1_ de power Up, 2 dispars làser des de el morro de la nau.

_Nivell 2_ de power Up, 2 dispars làser des de el morro, però de forma continua (es a dir, no surten en paral•lel).

_Nivell 3_ de power Up, 2 bales làser per salva(ara si que surten en paral•lel), es pot tirar de forma continua, si es clica un cop el boto surten 5 salves.

_Nivell 4_ de powerUp, foc continu, primer 2 salves amb 3 bales, després 3 salves amb 2 bales.

_Nivell 5_ de powerUp, com l’anterior però amb 3 bales per salva.

_Nivell 6_ de powerUp, primer 2 salves amb 4 bales, després 3 salves amb 3 bales.

_Nivell 7_ de powerUp, totes les salves tenen 4 bales.

_Nivell 8_, “large làser beam”, continu, però curt.

_Nivell 9_, “large làser beam”, continu i llarg.

#Míssil Power Up’s#

Tenen fins a 3 nivells (contant que el 0 es no tenir-ho), i s’usa al disparar amb l’arma normal, però tenen un cooldown una mica més llarg (cada 4 segons aprox.).
Igual que amb els powerUps vermell i blau, amb aquests si t’esperes una estona també van rotant entre els dos.

*Nuclear míssil*; Representat amb una M groga, Segueix una trajectòria precalculada, verticalment, xoca i explota amb el primer objecte que toca. Fa més mal que el Homing míssil, va bé contra objectius grans com boss’s, fa 1 punt de mal, però te area de mal (explosio).

_Nivell 1_; 2 míssils , un a cada banda del morro de la nau, desviats uns 5º.

_Nivell 2_; 4 míssils, 1 inicial, i 4 mes que el segueixen, verticalment.

_Nivell 3_; 4 míssils igual, però ara els 2 finals es desvien més.

*Homing míssil*; es troba amb una H verda. Els míssils homing segueixen als enemics automàticament. Aquests a diferencia dels nuclears no tenen area d’explosió.

_Nivell 1_: 2 míssils amb seguiment limitat.

_Nivell 2_: 4 míssils, més ràpids i amb millor seguiment.

_Nivell 3_: 4 míssils, més grans, amb les mateixes capacitats de seguiment.

#Bombes#
Al inici del joc es comença amb 3 bombes, i sen poden recollir més fins a un límit de 7. Dona punts extra si en reculls més (5000), però al acabar la partida, per cada bomba es donaran punts extra (1000).

Això en web
Quan llences la bomba, durant  (aprox 2)segons es produeix una explosió en l’àrea de llançament, que danya per temps a les unitats enemigues en aquella zona.

En pc funciona igual, però no es veu l’àrea de explosió, dura 4 segons l’explosió i 3 aprox el llançar-la, durant l’explosió hi ha unes pampallugues
La següent es pot llençar a partir de que l’efecte de l’anterior (final de a explosió i animació) desapareixia. Afecta tant a totes les unitats ( no discrimina entre aeris o terrestres ).
La explosió també destrueix les bales enemigues.

#Boss’s#

*Desert Spider* (Mega Tanc, 1er Boss), el moviment del boss es completament lineal, a traves de unes vies pre-marcades.
El seu atac es basa en primer, rafegues als costats, en uns 30º del morro simètricament a cada banda  , son 4 rafegues (pot llençar 2 atacs com aquest una mica junts, per tant son 2 atacs de 4 rafegues alhora), i després, atacs lineals d’unes boles vermelles una mica més grans, que apunten directament a tu, 5 rafegues. Despres de les rafagues aquestes fa uns atacs lineals desde els canons laterals frontals i els que te al mig horitzontal, on dispara 4 ragagues en aquella direcció. A mesura que avança fa els atacs més seguits.

En teoria son 2 bessons, un marro (el 1er), i un verd. Fan el mateix, en la versió de pc només n’hi ha 1, el marro (crec).

*Flying Fox* (Nau horitzontal, 2on Boss), 

#Items#

*Medalles*, es troben en certs punts del mapa, sumen 500 punts a la puntuació total.

*Power Ups d’arma*, si ja estan al màxim donen 5000 punts.

*Power Ups de míssil*, si ja estan al màxim donen 5000 punts.

*Fairy*, Dona 10.000 punts i si has perdut vida et torna forces.

*Drac blau* : dona 3000 punts, es troba pel terra.

*Perfect PowerUp*, color blau amb una P, puja el nivell de arma i de míssil al màxim, si ja es tenen al màxim dona 10000 punts.

*1Up*, un quadrat verd, dona una vida extra (Només apareix al nivell 4 així que ens la pela).

#Enemics#

I’ll explain from the most common and simple foes to the hardest and complex (the names aren’t real).
To measure the health points of the units, I’ve taken as a guide the first power up you have: 2 yellow bullets, the weakest power in game.

###*LEVEL 1*

* *Tiny Land Tank* (HP = 2): It has a turret that fires a little bullet at you. The tank tries to aim to you to fire the bullet, which can’t be fired without fixing the objective, so a strategy could be moving around all the time so it can’t aim at you. If you dodge the bullet, you obtain 100 points, and if you fire at it, the tank loses its turret, becoming unavailable to attack. Still, the tank is alive and moving, and you have to fire at it again to destroy the tank completely and obtain 100 more points. The collision with it does not destroy you.

* *Kamikaze* (HP = 1): This is a unit that appears from the edge of the game screen (upper side or down side) and it goes for you very quickly, so its collision can destroy you. Despite this, he is fragile and can be defeated with one shot. Kamikaze gives you 150 points.

* *Yellow Airship* (HP = 8): You have to take 8 basic hits to defeat it. This airship shoots 3 bullets. One is vertical and aimed at you, and the other two are deflected to the left and right 30º aprox. From time to time, it sprints horizontally so it can dodge your bullets (these sprints are pre-programmed). It gives you 500 points.

* *Green Airship* (HP = 13-14) : It fires a 4 bullets burst from its wings aimed at you. When this airship is near you, it goes kamikaze mode and runs to your position. If it didn’t catch you, it will continue flying to the end of the screen, and then return to fly at you again while firing the burst. This time, 2 bursts of 4 bullets, a completely vertical shot without aiming. When he reaches the top, he disappears. This airship gives you 500 points.

* *Fixed Turret* (HP = 2): They give you 100 points. A fixed turret can’t move, but they fire at you until they are destroyed. The difference between the Tiny Land Tank is that these turrets have a time based shooting, instead of an aiming based shooting. They will shoot every X time regardless of where they are aiming at.

* *Disk Airship* (HP = 35 aprox.): They fire 2 bullets simultaneously from the left and another 2 from the right of the airship. These bullets can be eliminated if you shoot at them.

###*LEVEL 2*

* *Bird Airship* (HP = 1): They appear as a group of 8 (4 on the left side of the screen and 4 on the right). They go together and aim at you kamikaze style within a prefixed path. When the path is completed, they follow you until they die or are killed.
Rotating Tank:

En la versió de web, al pillar un powerUp de diferent color es reseteja el nivell, el enemics tenen més resistència, i els powerUps tenen menys nivells (en el web, les bales blaves es poden disparar sense cap cooldown). Apart canvia la proporció de joc (web vertical, pc horitzontal).

#Controls#
Raiden can be played for to players, with 3 buttons and one eight way joystick.
The joystick is used to move your plane around the screen but you always shoot forward. There are 3 buttons: the White one is for start the match, the red one for shoot, and the blue and the last one for using the special attack that is a bomb.
