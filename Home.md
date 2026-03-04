Color Eightball (or Rainbow Launcher) is an Unreal Tournament (1999) mutator that replaces the regular rocket launcher with a rocket launcher that shoots randomly colored balls with different effects. Effects include: freeze, fat explosion, redeemer, regular missile, and disintegrate. Available as a regular mutator and as Arena.

There are 6 random effects that will spawn out of the Color Eightball launcher:

* Blue Projectile - This is a blue projectile that just does normal rocket damage.
* Green Projectile - This will disintegrate the victim and spawn goo.
* Gold Projectile - This will cause the victim to increase in fatness until they explode.
* White Projectile - This will freeze the victim and leave an ice statue in place.
* Red Projectile - This is a redeemer. 
* Lava Projectile - This shoots a lava ball that spawns lava splash.

There is a menu setting to flag redeemer on and off.

It has been over 25 years since I first created this so I THINK the idea behind the name "Color Eightball" is that I was playing with the term Magic Eightball with different random messages, but in this case the messages are colored balls of death. At some point, I also called it the Rainbow Launcher so this name is also mixed into the code and in fact the package is called Rainbow.u.

***


**Below is the final text file that was included with the final UMOD installer:**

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