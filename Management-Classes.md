# Management Classes
In the src folder a number of management classes, each with different tasks, can be found. Below is an overview of those classes.

## BWTAInitializer
This class is used to initialize BWTA. The initialization occurs on a separate thread. This allows the bot to run without having to wait on this initialization. This does mean that at the start of the game, BWTA may not be initialized. When using BWTA, it is therefore a good idea to check the initialized boolean first, to see whether initialization has been completed yet.

## DebugMessages
This class allows the easy recording and displaying of debug messages. Calling the addMessage method allows you to write text to the screen. This text is displayed once every frame. The next frame, the message will no longer be displayed, unless it is added again. The addMessagePermanent method allows you to write a message to the screen permanently. This class also allows you to write to files and read from files easily. This is used to record results of past matches.

## DefensiveStructures
The DefensiveStructures class is used to manage defensive structure such as barracks and missile turrets. One DefensiveStructures object is created for every base that is built (including the starting base).

## PlayerProfile
The PlayerProfile class allows you to hard code the use of specific builds against certain opponents. This is a temporary solution. If an opponent were to change its build, our bot will be unable to adept. If the opponent uses a slightly different name, our bot also will not be able to select the appropriate build. The intention is that in future version, Tyr will be able to select the appropriate build based on the recorded previous experiences. In this case this class will no longer be needed.

## Scanner
This class tracks which parts of the map are visible. When the opponents main base has been destroyed, if he still has buildings left, this class will take over control of units and send them out to parts of the map that haven't been seen yet, to try to find the remaining buildings.

## SpaceManager
This class keeps track of what places of the map are walkable and buildable. It also keeps track of where on the map buildings have been built.

## StrategyDetector
This class keeps track of what strategy the opponent is using. This is purely for writing it to a file later, to record what strategy the enemy used. The rest of the program uses the ScoutGroup class to determine the strategy of the opponent.

## Tyr
This is the main class that performs all the logic for running the bot.

## WallOff
This class allows the bot to find the building placements for a walloff. It also manages the walloff so that it gets repaired when the buildings are damaged. It is however no longer used in recent builds and it has not been tested if it works together with the other systems.