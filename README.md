# Pokewilds Unhinged Version
<img width="12416" height="5024" alt="Kanto-Johto-Map" src="https://github.com/user-attachments/assets/d3a48ace-3594-4cb4-aad5-62234d5f9aba" />

# Description

- This started out as a mod for Pokewilds called the Gen 2 Sprite Recoloration Project. One thing led to another and it ended up becoming a whole entire game. I built an asset extractor for Gen 1 and 2 in C++ and it is built into the game so as to maintain legalities by shipping no official assets and instead having you provide your own game files on the first launch. After many code mods, code reengineering sessions, I got the Godot loading times and XXL world generation times down to around 1 minute. However, unhinged isn't just a laoding time fix, it's an artistic reimagining and remix of Gen 2.
  
- In this game you will still have access to Classic Pokewilds randomized island generation and freeplay game modes, Pokewilds field moves and Pokewilds farming with a bunch of my own new gameplay dynamics and art such as hunting, swordplay, gunplay, player health bar, my own new story mode, seamless one-room kanto-johto region, gym leaders, NPC's, wanted levels, drivable vehicles, romance, classic pokewilds freeplay, global online and local LAN multiplayer, coop story mode, recolored sprites, colosseum, gen 1 & 2 monsters only and a built-in map editor. Rated M for Mature. Read the instruction manual for a more complete game description and guide.

<img width="1538" height="1369" alt="Game Box Cover Publishable" src="https://github.com/user-attachments/assets/4769e300-70d4-45fd-8a28-c97d96f294a9" />

- To prepare for playing, create a folder somewhere on your device with your own legally obtained Crystal, Red, Gold, Silver and Yellow game files, they should all end in .gbc aside from Red which will be .gb and should all be Europe/USA or just USA. So to be clear, you need to provide 5 of your own game files in order to get this game to launch. This is a part of my committment to not ship official assets, and to protect this project's longevity.

- The game will extract all of its needed assets from these five game files on the first launch since this game does not ship any of official art but rather some custom art, along with code-patching which uses code to recolor the sprites and tiles from the game files you provide during the first launch. You will be building a gen 1-2 only version of Pokewilds from legally owned art on your
device the first time you launch the game and every time after that, the game will already have those assets extracted and ready to use, so the first launch takes longer. The .gbc and .gb game files are not needed after the first launch.

# Credits

- Credits to SheerSt, as the original founder, developer and creator of Pokewilds as well as all of his contributors like Fourlastor, Seiinity, Fintastic and more who are working on the 0.9 release, Unhinged is not the 0.9 release, this is a very different direction but comes from the same foundation. [Original Pokewilds Repo](https://github.com/SheerSt/pokewilds)

- Credits to TryTheSauceBoss @ [Pokewilds Godot](https://github.com/TryTheSauceBoss/Pokewilds-Godot) and PuniPuni @ [LOGII Online](https://github.com/Divinakra140/Legacy-of-Goku-II-Online) who's games I have both been a development teammate on, and both games contain code that is also in this game. This game is somewhat of a code-child of those two parents along with my very own closed source Godot combat system and a ton of code unique to this game. I won't be opening unhinged source code, since my combat system is also used in unrelated paid projects, although the two code credits here are both open source and feel free to have at either of those. There have been enhancements and massive modifications and reengineering that has been done to the code, so the game generates worlds much faster than it did in Sauce's Game due to Unhinged using a tile and collision system more similar to LOG2 Online, thats the gist of it, without going into too much detail. Mac just got 60 seconds flat for a XXL world generation, Weak Legacy Android Device got 1 min 24 seconds for XXL world generation, let me know how fast windows is for you!

- Credits to MegamanOmega and Shockslayer for allowing me to utilize the Crystal Clear overworld monster sprites, which were not fully colored but gave me a nice head start, and are a fresh take on the gen 2 artwork, which look different than pokewilds overworld sprites, which I then recolored and modified the anatomy of to better fit with my vision of how this game will look.

- Last but not least, major credit in this game goes to NoNoseYaKnow @ [Pokewilds-Android](https://github.com/NoNoseYaKnow/Pokewilds-Android) who has been developing Java Pokewilds beyond the 0.8.11 Release by SheerSt, he has added much to the game, and is responsible for the code running behind the throwable overworld balls that you can access in this game with left trigger and hold the left trigger to select ball type. He also developed the code of throwing your monster in a ball and then using it's field move all in the same step, which is available in classic Pokewilds freeplay by holding right and left trigger at the same time and then using the dpad left and right to select which field move. 

# Target Audience Disclaimer and AI use Disclosure

- This Game is for mature audiences only. I mean that. It is not a family friendly game. It is intended for 17+ even though on the surface it might look like a family friendly and very familiar game, it is not, and you will find out quickly in gameplay that the freedoms granted to the player allow for all kinds of crime and such, which is optional, but nonetheless, violent and inappropriate for sensitive audiences. I know this game may trigger or upset some people both because it is essentially a genre remix of a fan-favorite as well as the fact that it's codebase has some AI assisted code in it. If none of this appeals to you, simply disregard this project. I also suspect this game will entertain some people who have always wanted to have more freedom and diversity of gameplay mechanics and modes in the world we know and love and many may be refreshed by a new story mode in a familair world, almost like playing a modern sequel/prequel to a classic game. 

- This game was developed with the assistance of AI, as both code bases have AI-Assisted code and I used AI to help me integrate the code bases into one game and speed up the development process. Just know that no AI art will be found in this game; all of it is just extracted art straight from your game files, patched (modified and recolored) on first launch by the game's code along with some hand made sprite art that gets shipped as well. The only piece of AI art, is the Pokewilds logo on the back of the box art below, along with the "compatible with mac, pc and android badges". The rest of the box art is my own hand made art and I basically just got burnt out drawing the logos and it turned out to be more tedious after the first few, and I just pulled up chatgpt and asked it to generate the logo and threw that on the back. I also ended up using chatgpt to generate some controller diagrams in the Instruction Manual. 


<img width="1724" height="1382" alt="Box Back Publishable" src="https://github.com/user-attachments/assets/7884dc58-325a-4696-9212-5d578cbfbfc6" />

# Intention and Supported Platforms

My intention here is to make the game feel more like a mysterious GBC box that you happened to stumble upon in the retro game store, only to find out there was a story set between Red and Gold, that you somehow missed out on this game, and all you have to go on is the box front and back and the instruction manual inside. That is why I am intentionally not writing too much on this Github readme, to keep the experience novel, because there are so many fun new dynamics in this game that would take a small book to describe (which is what the instruction manual is). 

My intention also is to make Pokewilds exactly as I wanted it to be. This game does not take into account any one else's visions or desires, and I do not plan on accommodating any requests for new added features or characters, think of this as a private stash of Pokewilds mods bundled into one playable package that I decided to make public. 

Note* This is not a .gbc game and will not work in gbc emulators, it will only run on windows, Mac or Android. Keyboard and mouse works on desktop, as well as gamepad.

I do not plan on supporting any other platforms or audiences. So please try to keep issues focused on bugs and describing them in detail, that will probably be the only thing I add to this is bug fixes rather than more features.
