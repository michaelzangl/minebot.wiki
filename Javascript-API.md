With /minebot js, a custom javascript file can be executed. This is the documentation of this feature.

# Basic principle
The javascript file is executed independently from the main game loop. That means that you could compute pi and the game would still continue to run as normal. But as soon as you want to influence the game state, the game is paused for it, so that you do not need to care about that. The game stays paused and you can do whatever, like scanning for entities, but you need to call a resume operation after you are finished so that the game may continue.

Mind that you can freeze Minecraft by adding an infinite loop to your javascript.

# Events
Still to decide how this is done. Events that should be handled:
* A generic Tick-Event (called every tick)
* A death event
* Hurt event
* Bot errors (like not standing on ...)

# Strategies
Minebot works with socalled strategies. A strategy tells the bot what to do until the strategy states that it is done. Strategies can be stacked, in which case the strategies higher up the stack act as dominant strategies. Lower strategies get can work as soon as the higher strategies are done. The higher ones can take over any time, but most of them let the lower strategies finish the current piece of work before they take over.

Higher strategies can also force the lower ones to abort. This is e.g. used by the stop strategies.

# Command list
All commands are accessible using the minescript-Object. You can use a with-Statement if you want to, mind that there might also be other, undocumented functions.
## safeStrategy(String...): ScriptStrategy
Evaluates a given minebot command and returns the stategy that it would result it. This strategy is added with some safeguards according to the settings.

## strategy(String...): ScriptStrategy
This gives you the single strategy that command would result in. For mining this would be the mine strategy, without any protective strategies.

## stack(ScriptStrategy...): ScriptStrategy
Stacks multiple strategies. The first one is the most important one, and so on. 

## doStrategy(ScriptStrategy)
Starts executing the strategy. Your script will pause until the strategy is done.

## doNothing()
Continue the game. Call this every time you accessed some minescript functions and you want the player to keep playing. This will let the gameloop continue to run. Mind that your next minescript call is delayed until the next game tick and will then pause the game loop again.

## serverCommand(String)
Send a command to the server. This will also let the game loop continue.

## setDescription(String)
Sets the description that is displayed in the top right hand corner of the screen.
