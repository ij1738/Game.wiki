# The Good, The Bad And The Drunk
This is a game about a drunken cowboy who enters a bar seeking more alcohol, due to his withdrawals he cannot survive without alcohol for very long, he tells a terrible bar joke to everyone which prompts everyone to start throwing things at him booing and getting outraged. Survive the time-limit and the ever increasing furious crowd to win!

**Requirements to run this project**

- PyGame
- Python 3.2+
- 800x600 Display
- Keyboard And Mouse/Controller
- MacOS/Windows 7 or newer
- 1GB RAM
- 200MB Storage Avaliable
- CPU 1GHZ + 2 Cores

**Other Useful Information**

1. [Discord Server](https://discord.gg/H5E7HBUdVk)
2. [Checklist](https://docs.google.com/spreadsheets/d/1v229R7l0mTcvrnrb0vW_UGQEkUGpPu3uLcxCj13YRHc/edit#gid=1386834576)
3. [Write-up](https://docs.google.com/document/d/1frIq7qKG5ZQoPjVNes0Pxc5VhkG27GgfHQkJwp5b-M4/edit?usp=sharing)
4. [GitHub Page](https://github.com/Avodey/Game)

Please Note If You're Unable To Access Any Of These Links, Request For Access

Ensure To Add Comments Using: #to make a comment
The Reason For This Is To Make The Code More Understandable To Each Member Of The Team

Project Team Members:

- Toby
- Oliver
- Izak
- Iana

**All images and sprites were created in-house and do not infringe on copyright usage.**

**Game Requirements**

We had requirements for our project and what criteria we wanted to meet. 

- Cowboy themed object avoidance game
- Create a playable character
- Have a main menu
- Have a scoring system
- Have a time limit
- Have a health system
- Have a drunkness mechanic, more alcohol = less control of character
- Have objects around the map to make it harder for the player to move
- Have colourblind functionality to assist with the player
- Have consumable alcohol
- Have projectiles thrown at the playable character
- Pixel art

Initial Design Concept
2D action game - moving a character to avoid/collect things in a time limit/until you die.
Concept -> gameplay -> visuals -> sound effects/music -> finishing touches such as a launcher
Adding functionality such as shooting or picking up items.

Design Fundamentals

Must collect alcohol or it’s game over
Two variables when collecting alcohol

Bottles will be removed quickly from the game screen as they will break and the player will get more drunk with the more alcohol that they consume as the game goes on.


Transcription:
Keep drunk cowboy Saloon you’re a cowboy avoiding bottle throwing is the mid point that we came up with
The reason for this is because the initial concept was too advanced and would’ve required far more time. This concept was originally where an alcoholic cowboy sneaks into a saloon, he has a minute to take as much alcohol as possible, each bottle that is taken will increase player’s score with an animation of him drinking it, the catch is the character will get more drunk, more on that in a minute. Afterwards he has to escape a chase with law enforcement for robbery, this is where the drunkness comes in as the movements come random. The issue with this idea was that it was also going to have several endings so it’d be too complex.

The new idea that’s been refined is The Good, The Bad, And the drunk

This is the game where a drunk cowboy caused issues in a saloon and has to avoid being hit by bottles, there will be different types of bottles that'll have different effects on the player.

The reason we’ve went with this idea is because it’s unique to the concept, it’s enjoyable, has replayability and is something new for people to play.

The player has to drink alcohol with a chance to get a powerup to survive as his health will go down but as the levels/time goes on it gets more difficult for the player as the enemies throw faster but the player becomes more drunk which adds more random movements increasing difficulty

<img width="750" alt="Screenshot 2023-10-27 at 12 14 23" src="https://github.com/Avodey/Game/assets/130594121/5108e1c8-3f38-4878-bee2-f72a76b400ad">

In this diagram, it explains how the functionality varies from the player to the enemy. The enemy in this case is the bottles being thrown, hence why I haven’t fully said that it has movement, but rather a projectile. The reason why this is the enemy is because it deducts player life. Some bottles are better for the player, in this case, the white bottle can provide health to the player but also adds drunkenness, this is required because the player will lose health over time and will need to heal up. The drunkenness feature will make the player’s character move on its own in different directions increasing the difficulty for the player.

![menulayout](https://github.com/Avodey/Game/assets/130594121/e70fc664-2316-4963-bcff-d5abd82c2392)

In this diagram, we show how each Python file within the project interacts and navigates with one another. The game starts off in the MainMenu.py which can navigate into the settings tab which then can access the ColourBlind.py file to apply colourblind settings. The other route is when the start button is pressed which is taken into the Cutscene.py where the cutscene plays out, after this cutscene is complete, it loads into the Main.py where the main game is based. This is where all the other Python files such as Player.py and Bottle.py etc. are all imported so that different aspects such as the player and bottle functionality can be used from separate files for optimization and cleanliness/readability of the code. After the player loses they'll be taken to the NextMainMenu.py which is a clone of the MainMenu.py but instead of going to the Cutscene.py all over again it'll go straight to the game to save on time.


Continued development and problem solving, Toby worked on correcting code mistakes with the character input while Isaac worked on understanding how to implement code to aid in future development. Oliver worked on implementing the background image he created earlier and began researching how to implement a timer mechanic as discussed in the initial concept, the flickering issue was also resolved within the code alongside more advanced movement that allowed for all arrow key directions.

The team worked on fixing the delayed timer issue. Izak and Toby were chief code fixer’s in this regard as both worked on various solutions to the problem. Together the team found the cause for the issue which was two instances for an event with a quit command, after this was merged the issue no longer persisted.

Izak worked on the main menu today for the game while Iana has implemented a colour blindness accessibility feature and worked on further assets. Toby has been attempting to create the Bottle class within the game to get the bottles to spawn on the side of the screen. Oliver continues to get a collision feature in the game in order to create the main gameplay loop of collecting power up bottles while avoiding damaging bottles.

Izak continued on menu development as well as adding sound files to Github to work on sound production. Iana continued to work on the colourblindness code for accessibility functionality. Toby and Oliver worked on collision code attempting to create functionality in order for the game to work correctly. The team is getting closer to the end of goal of a finished product and continues to communicate well and effectively outside of scheduled class time.

Team members continue to work on assets and code they have been self-assigned. Izak has continued working on, and largely completed his menu and music functionality. Iana has assisted Oliver and Toby with hit box code, with Toby making a breakthrough with drawing hit boxes on screen using Pygames rect code. Oliver also adjusted and uploaded new sprite images to create the illusion of the character walking when keys are pressed.

The last days before the presentation week the team worked on getting a final collision code working as well as adding last minute gameplay elements. The final task will be to tidy the code base by removing old elements and making sure it's readable and functional.
