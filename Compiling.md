In order to compile this code you need to follow the following steps.

**You must own and have installed Unreal Tournament (1999)**<br/>

Fun fact - you cannot still buy it. Please check out the following locations for information:<br/>
* https://github.com/OldUnreal/UnrealTournamentPatches - Old Unreal Patch Repository
* https://www.oldunreal.com/ - Old Unreal
* https://ut99.org/ - UT99.org
* https://unrealarchive.org/unreal-tournament/index.html
* https://planetunreal.gamespy.com/index.html
* https://discord.com/invite/unrealtournament

~~You can still buy it though!<br/>~~
* ~~http://www.gog.com/gamecard/unreal_tournament_goty~~
* ~~http://store.steampowered.com/app/13240/~~

* Here is a guide on getting UT 99 up and running on new machines - https://ut99.org/viewtopic.php?f=6&t=12927

Make sure to check out the Old Unreal site and repository as well as the Discord server. 

<br/>
 

* Extract code to root folder of your Unreal Tournament into a folder called "Rainbow". Ex: D:\UnrealTournament\Rainbow
* I will be using D:\UnrealTournament as placehoder - replace with your install path.
* You will only need the system, models, and textures folders. 
* Extract the file Rainbow.int into the D:\UnrealTournament\System. Everything else is compiled versions or installers.
* Edit D:\UnrealTournament\System\unrealtournament.ini and add "EditPackages=Rainbow" under [Editor.EditorEngine]
* Delete any Rainbow.u file in your D:\UnrealTournament\system folder.
* Open a command prompt in D:\UnrealTournament\system folder.
* Execute command "ucc make"
* If there are no errors it will dump Rainbow.u into the system folder and next time you start the game it will be available as a mutator.

<br/>

* If you want to serve you have to add the following line to your D:\UnrealTournament\system\unrealtournament.ini file under [Engine.GameEngine]: ServerPackages=Rainbow
* If you want to create an installer (like the Color-Eightball.umod included in repo) you will need to use a tool like UMODWizard

