Color Eightball (or Rainbow Launcher) is an Unreal Tournament (1999) mutator that replaces the regular rocket launcher with a rocket launcher that shoots randomly colored balls with different effects. Available as a regular mutator and as Arena.

There are 9 random effects that will spawn out of the Color Eightball launcher:

* Blue Projectile - This projectile just does normal rocket damage.
* Green Projectile - This projectile will disintegrate the victim and spawn goo.
* Yellow Projectile - This projectile will cause the victim to increase in fatness until they explode.
* White Projectile - This projectile will freeze the victim and leave an ice statue in place.
* Red Projectile - This projectile is a redeemer from the game. 
* Purple Projectile - This projectile is a redeemer shockwave with no damage - pushes players around.
* Lava Projectile - This projectile is a lava ball that spawns lava splash.
* Teleport Projectile - This projectile will teleport you to a random location in the map.
* Black Hole Projectile - This will launch and spawn a black hole for pure chaos. 


There is a mutator menu setting to flag redeemer on and off.

<img width="584" height="416" alt="image" src="https://github.com/user-attachments/assets/6ca29922-5046-49b8-b1d0-b549901a8abd" />


***

It has been over 25 years since I first created this so I THINK the idea behind the name "Color Eightball" is that I was playing with the term Magic Eightball with different random messages, but in this case the messages are colored balls of death. At some point, I also called it the Rainbow Launcher so this name is also mixed into the code and in fact the package is called Rainbow.u.

***


**Below is the final text file that was included with the final UMOD installer from 2000:**

This is the color_eightball read me file. 

I can honestly say I will never work on this again. I worked on it briefly in early 2000. There are
some bugs, and many features which never got implemented. Basically, it boils down to this:

Replace the rocket launcher with another rocket launcher that launches different colored projectiles.
Oh yeah, it launches the different colors randomly.

* Green Projectile  = Disintegration
* Red Projectile    = Redeemer
* White Projectile  = Freeze
* Yellow Projectile = Fat Increment to Explosion
* Blue Projectile   = Regular Rocket Explosion

All the same physics apply for the rocket launcher, 6 at a time, etc, etc.
Play around with it, you will see.

You can turn OFF the redeemers in the Config Menu if they become too annoying.

Known Bugs:

Basically, I am not sure which version this is, but here are things I know I never fixed.

- Sometimes, it still says "PlayerName was slimed." when killed by Color Eightball.
- Sometimes, one of the yellow projectiles will get stuck in the floor. (wtf?)
- The collision radius, and other projectile physics is somewhat askew at times. 
  Basically, it appears that the actual size of the projectile may not match the size of the graphic.    
  bah. It's playable.
- Certain projectiles still have smoke trails (oopsy).
- Probably many more.

Just to tell you about a few funny bugs I fixed.

- Fixed bug where if hit by teammate with yellow projectile, it would damage you -1000, but since team 
  damage was off, you wouldn't die, BUT you would drop ALL of your inventory. NICE. So basically, you  	
  could run around with no weapons. Heh.
- Fixed disintegration bug where you would just disappear and drop weapons and not actually die. 


There is one Easter Egg, unfortunately, it is fairly easy to figure out. Enjoy.

A few things you should know:

U4E freeze gun code (for white projectile) used with permission of -Holger-.
Testing
	- Jalepeno
	- -b
	- Tenacious D


If you want to serve this bitch, you have to add the following line to your unrealtournament.ini file under [Engine.GameEngine]:

ServerPackages=Rainbow

Enjoy.

Bog_wraith


***


Here is instructions on how to compile - https://github.com/rc6750/Color-Eightball/wiki/Compiling