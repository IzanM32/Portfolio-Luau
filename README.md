#Imalo's portfolio guide

I will upload more text to this README whenever i upload more stuff.

##Leaderstats
The "Leaderstats" file is made more recently. It makes a functional leaderboard and stores values in IntValue's (I know its not optimal).
Also, it loads the players data whenever he spawns.
Lastly, it makes the parts of the obby have a TweenService (animation) it bassically makes them move down once the player has touched them.

##Chest openers
The Chest opener files (both the local one and the server one) are made in Luau.

###Server script
It clones chests from the ReplicatedStorage from a item called "Chest", with a :Clone() creates chests located randomly from -100 to 100 in Cframe.
Creates a IntValue inside the player called "luck" (It will be more important in future editions).

###Local Script
It makes, once the player has touched the proximity prompt from the chest a animation in a new Frame that escalate from 1 to 1000 and from 1000 to the number of luck that the player has.
If you want to try and break, go on, every upgrade is greatly appreciated.
